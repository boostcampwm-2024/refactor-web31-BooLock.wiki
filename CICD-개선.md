## 개선 전

```yaml
name: ci/cd action

on:
  push:
    branches: ['dev']
  pull_request:
    branches: ['dev']

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4
      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20.x'

      - name: Install Pnpm
        run: npm install -g pnpm

      - name: Package install with pnpm
        run: pnpm install:all

      - name: Set BE .env
        run: |
          echo "MONGO_URI=${{ secrets.MONGO_URI }}" > apps/server/.env
          echo "SSH_HOST=${{ secrets.SSH_HOST }}" >> apps/server/.env
          echo "SSH_PORT=${{ secrets.SSH_PORT }}" >> apps/server/.env
          echo "SSH_USER=${{ secrets.SSH_USER }}" >> apps/server/.env
          echo "SSH_PASSWORD=${{ secrets.SSH_PASSWORD }}" >> apps/server/.env
          echo "SSH_DATABASE_HOST=${{ secrets.SSH_DATABASE_HOST }}" >> apps/server/.env
          echo "SSH_DATABASE_PORT=${{ secrets.SSH_DATABASE_PORT }}" >> apps/server/.env
          echo "LOCAL_PORT=${{ secrets.LOCAL_PORT }}" >> apps/server/.env
          echo "IS_LOCAL=true" >> apps/server/.env
          echo "SERVER_CORS_ACCEPT=http://localhost:5173" >> apps/server/.env
          echo "S3_ACCESS_KEY=${{ secrets.S3_ACCESS_KEY }}" >> apps/server/.env
          echo "S3_SECRET_KEY=${{ secrets.S3_SECRET_KEY }}" >> apps/server/.env
          echo "S3_BUCKET_NAME=${{ secrets.S3_BUCKET_NAME }}" >> apps/server/.env

      - name: Set FE .env
        run: |
          echo "VITE_SERVER_URL=http://localhost:3000" > apps/client/.env
          echo "VITE_STATIC_STORAGE_URL=${{ secrets.VITE_STATIC_STORAGE_URL }}" >> apps/client/.env

      - name: Set Nginx SSL files
        run: |
          mkdir -p apps/client/ssl
          echo "${{ secrets.SSL_FULLCHAIN }}" > apps/client/ssl/fullchain.pem
          echo "${{ secrets.SSL_PRIVKEY }}" > apps/client/ssl/privkey.pem

      - name: Buld Frontend
        run: |
          cd apps/client
          pnpm run build

      - name: Build Backend
        run: |
          cd apps/server
          pnpm run swagger-auto
          pnpm run build

      - name: Build base image
        run: |
          docker build . --file Dockerfile.base --tag ${{ secrets.DOCKERHUB_USERNAME }}/boolock_base_test:1.0
          docker tag ${{ secrets.DOCKERHUB_USERNAME }}/boolock_base_test:1.0 base-image

      - name: Build frontend and backend images
        run: |
          docker build . --file apps/client/Dockerfile --tag ${{ secrets.DOCKERHUB_USERNAME }}/boolock_client_test:1.0
          docker build . --file apps/server/Dockerfile --tag ${{ secrets.DOCKERHUB_USERNAME }}/boolock_server_test:1.0

      - name: Login to Docker Hub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_PASSWORD }}

      - name: Docker Hub push
        run: |
          docker push ${{ secrets.DOCKERHUB_USERNAME }}/boolock_base_test:1.0
          docker push ${{ secrets.DOCKERHUB_USERNAME }}/boolock_client_test:1.0
          docker push ${{ secrets.DOCKERHUB_USERNAME }}/boolock_server_test:1.0

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Login to Docker Hub
        run: sudo docker login -u ${{ secrets.DOCKERHUB_USERNAME }} -p ${{ secrets.DOCKERHUB_PASSWORD }}

      - name: Deploy with docker
        uses: appleboy/ssh-action@v0.1.6
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USER }}
          password: ${{ secrets.SSH_PASSWORD }}
          port: ${{ secrets.SSH_PORT }}
          script: |
            cd boolock/refactor/web31-BooLock
            git checkout dev
            git pull origin dev

            echo "MONGO_URI=${{ secrets.DEPLOY_MONGO_URI }}"  > apps/server/.env
            echo "IS_LOCAL=false" >> apps/server/.env
            echo "SERVER_CORS_ACCEPT=${{ secrets.DEPLOY_SERVER_CORS_ACCEPT }}" >> apps/server/.env
            echo "S3_ACCESS_KEY=${{ secrets.S3_ACCESS_KEY }}" >> apps/server/.env
            echo "S3_SECRET_KEY=${{ secrets.S3_SECRET_KEY }}" >> apps/server/.env
            echo "S3_BUCKET_NAME=${{ secrets.S3_BUCKET_NAME }}" >> apps/server/.env

            echo "VITE_SERVER_URL=${{ secrets.DEPLOY_VITE_SERVER_URL }}" > apps/client/.env
            echo "VITE_STATIC_STORAGE_URL=${{ secrets.VITE_STATIC_STORAGE_URL }}" >> apps/client/.env

            sudo docker compose pull
            sudo docker compose down
            sudo docker compose up -d --build
            sudo docker image prune -f
```

- 사실 지금 워크플로우는 문제점이 많다. 제대로 조사해보지 않고, 옛날에 내가 해봤던 프로젝트에서 다른 팀원이 짜줬던 코드를 이것저것 붙여넣은 정도이다.
- docker 이미지를 만들어놓고 제대로 사용안하고 deploy에서 또 빌드 시도를 하고 있다던가.. 좀 엉망진창이다.

![image](https://github.com/user-attachments/assets/10343d3a-be78-475a-9469-ec42adfb4bbc)

- 현재 cicd 총 소요시간을 보면 대강 2분 30초~3분정도 걸린다.
- cicd 속도를 줄이고 효율적으로 활용하기 위해선 아래 문제들을 해결해야한다.
    1. build 과정에서 올린 docker hub image를 deploy에서 쓰고 있지 않는다는 점
    2. docker hub 사용 자체를 못하고 있었다는 점
    3. pr올릴때도 deploy가 동작한다는 점
- **최종목표**
    - **cicd 속도 1분대로 줄이기**
    - **pr / push 별, 브랜치 별 시나리오를 분리하여 불필요한 스크립트 실행 없애기**

## +) 왜 Docker hub를 사용하는가?

- 본격적으로 개선작업을 시작하기에 앞서, 궁금한 점이 있다. 왜 다들 docker를 활용하는 cicd 작업에서 docker hub를 사용하는 것일까?
    - https://hudi.blog/deploy-with-docker-and-github-actions/ , https://velog.io/@leeeeeyeon/Github-Actions%EA%B3%BC-Docker%EC%9D%84-%ED%99%9C%EC%9A%A9%ED%95%9C-CICD-%EA%B5%AC%EC%B6%95 이런 github action+docker를 사용하는 cicd 구축 방식에 대한 글들은 대부분 docker hub를 사용한다.
- docker hub에다가 이미지를 미리 빌드해서 올려놓고 배포할 때 그냥 가져와서 쓰면 되기에 배포 시간이 빌드 시간이 사라져 배포시간이 줄어든다는 것은 알겠다.
- 다만, 어차피 build 스텝에서 계속 이미지를 새로 빌드하여 hub에 올린다면 그냥 deploy 스텝에서 로컬에서 빌드하고 배포하는 것과 큰 차이점이 있나? 싶다.
- 어떤 장점으로 사용하는 것인지, 속도는 또 어떻게 달라지는지 비교하기 위해서 2가지 시나리오 모두 테스트해보려고 한다.
- 피어세션때 다른 분의 의견을 여쭤보니 그 팀도 같은 고민을하다가 **이미지 버전관리나 추적에 용이할 것 같아** 허브에 이미지를 올린다고 하셨다.

## Docker Hub를 사용하지 않고 로컬(서버)로 docker 빌드하기

```yaml
name: ci/cd action

on:
  push:
    branches: ['dev']
  pull_request:
    branches: ['dev']

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4
      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20.x'

      - name: Install Pnpm
        run: npm install -g pnpm

      - name: Package install with pnpm
        run: pnpm install:all

      - name: Set BE .env
        run: |
          echo "MONGO_URI=${{ secrets.MONGO_URI }}" > apps/server/.env
          echo "SSH_HOST=${{ secrets.SSH_HOST }}" >> apps/server/.env
          echo "SSH_PORT=${{ secrets.SSH_PORT }}" >> apps/server/.env
          echo "SSH_USER=${{ secrets.SSH_USER }}" >> apps/server/.env
          echo "SSH_PASSWORD=${{ secrets.SSH_PASSWORD }}" >> apps/server/.env
          echo "SSH_DATABASE_HOST=${{ secrets.SSH_DATABASE_HOST }}" >> apps/server/.env
          echo "SSH_DATABASE_PORT=${{ secrets.SSH_DATABASE_PORT }}" >> apps/server/.env
          echo "LOCAL_PORT=${{ secrets.LOCAL_PORT }}" >> apps/server/.env
          echo "IS_LOCAL=true" >> apps/server/.env
          echo "SERVER_CORS_ACCEPT=http://localhost:5173" >> apps/server/.env
          echo "S3_ACCESS_KEY=${{ secrets.S3_ACCESS_KEY }}" >> apps/server/.env
          echo "S3_SECRET_KEY=${{ secrets.S3_SECRET_KEY }}" >> apps/server/.env
          echo "S3_BUCKET_NAME=${{ secrets.S3_BUCKET_NAME }}" >> apps/server/.env

      - name: Set FE .env
        run: |
          echo "VITE_SERVER_URL=http://localhost:3000" > apps/client/.env
          echo "VITE_STATIC_STORAGE_URL=${{ secrets.VITE_STATIC_STORAGE_URL }}" >> apps/client/.env

      - name: Buld Frontend
        run: |
          cd apps/client
          pnpm run build

      - name: Build Backend
        run: |
          cd apps/server
          pnpm run build

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Deploy with docker
        uses: appleboy/ssh-action@v0.1.6
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USER }}
          password: ${{ secrets.SSH_PASSWORD }}
          port: ${{ secrets.SSH_PORT }}
          script: |
            cd boolock/refactor-web31-BooLock
            git checkout dev
            git pull origin dev

            echo "MONGO_URI=${{ secrets.DEPLOY_MONGO_URI }}"  > apps/server/.env
            echo "IS_LOCAL=false" >> apps/server/.env
            echo "SERVER_CORS_ACCEPT=${{ secrets.DEPLOY_SERVER_CORS_ACCEPT }}" >> apps/server/.env
            echo "S3_ACCESS_KEY=${{ secrets.S3_ACCESS_KEY }}" >> apps/server/.env
            echo "S3_SECRET_KEY=${{ secrets.S3_SECRET_KEY }}" >> apps/server/.env
            echo "S3_BUCKET_NAME=${{ secrets.S3_BUCKET_NAME }}" >> apps/server/.env
            echo "NODE_ENV=production" >> apps/server/.env

            echo "VITE_SERVER_URL=${{ secrets.DEPLOY_VITE_SERVER_URL }}" > apps/client/.env
            echo "VITE_STATIC_STORAGE_URL=${{ secrets.VITE_STATIC_STORAGE_URL }}" >> apps/client/.env

            sudo docker compose down
            sudo docker compose up -d --build
            sudo docker image prune -f

```

- build할 때 Docker hub에 이미지를 올리거나, deploy할 때 docker hub에 로그인 할 필요가 없기에 docker hub 관련 코드들은 전부 삭제해주었다.

![image](https://github.com/user-attachments/assets/bfca2258-6fe7-408c-8f35-15850eaeaa25)

![image](https://github.com/user-attachments/assets/c065e16d-c624-4217-9ba8-83fe6b4d1ff8)

- 총 시간은 **44초**가 걸렸다.

## Docker Hub 사용하기 (캐싱x)

```yaml
name: ci/cd action

on:
  push:
    branches: ['dev']
  pull_request:
    branches: ['dev']

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4
      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20.x'

      - name: Set BE .env
        run: |
          echo "MONGO_URI=${{ secrets.DEPLOY_MONGO_URI }}"  > apps/server/.env
          echo "IS_LOCAL=false" >> apps/server/.env
          echo "SERVER_CORS_ACCEPT=${{ secrets.DEPLOY_SERVER_CORS_ACCEPT }}" >> apps/server/.env
          echo "S3_ACCESS_KEY=${{ secrets.S3_ACCESS_KEY }}" >> apps/server/.env
          echo "S3_SECRET_KEY=${{ secrets.S3_SECRET_KEY }}" >> apps/server/.env
          echo "S3_BUCKET_NAME=${{ secrets.S3_BUCKET_NAME }}" >> apps/server/.env
          echo "NODE_ENV=production" >> apps/server/.env
      
      - name: Set FE .env
        run: |
          echo "VITE_SERVER_URL=${{ secrets.DEPLOY_VITE_SERVER_URL }}" > apps/client/.env
          echo "VITE_STATIC_STORAGE_URL=${{ secrets.VITE_STATIC_STORAGE_URL }}" >> apps/client/.env
      
      - name: Set Nginx SSL files
        run: |
          mkdir -p apps/client/ssl
          echo "${{ secrets.SSL_FULLCHAIN }}" > apps/client/ssl/fullchain.pem
          echo "${{ secrets.SSL_PRIVKEY }}" > apps/client/ssl/privkey.pem
      
      - name: Login to Docker Hub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_PASSWORD }}

      - name: Build base image
        run: |
          docker build . --file Dockerfile.base --tag ${{ secrets.DOCKERHUB_USERNAME }}/base-image:latest
          docker tag ${{ secrets.DOCKERHUB_USERNAME }}/base-image:latest base-image
      
      - name: Build frontend and backend images
        run: |
          docker build . --file apps/client/Dockerfile --tag ${{ secrets.DOCKERHUB_USERNAME }}/boolock_client_test:latest
          docker build . --file apps/server/Dockerfile --tag ${{ secrets.DOCKERHUB_USERNAME }}/boolock_server_test:latest
      
      - name: Docker Hub push
        run: |
          docker push ${{ secrets.DOCKERHUB_USERNAME }}/base-image:latest
          docker push ${{ secrets.DOCKERHUB_USERNAME }}/boolock_client_test:latest
          docker push ${{ secrets.DOCKERHUB_USERNAME }}/boolock_server_test:latest
  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Deploy with docker
        uses: appleboy/ssh-action@v0.1.6
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USER }}
          password: ${{ secrets.SSH_PASSWORD }}
          port: ${{ secrets.SSH_PORT }}
          script: |
            cd boolock/refactor-web31-BooLock
            git fetch origin
            git checkout refactor/13
            git pull origin refactor/13

            echo "DOCKERHUB_USERNAME=${{ secrets.DOCKERHUB_USERNAME }}" > .env
            echo "${{ secrets.DOCKERHUB_ACCESS_TOKEN }}" | docker login -u ${{ secrets.DOCKERHUB_USERNAME }} --password-stdin

            sudo docker compose pull
            sudo docker compose down
            sudo docker compose up -d
```

![image](https://github.com/user-attachments/assets/fd486daa-6347-40dc-a03e-fe238d69b5db)

![image](https://github.com/user-attachments/assets/4313dab4-1aa1-4dbb-8889-a8e48369d55b)

- build 과정에서 Docker 이미지 생성 후 Docker Hub에 push하고, deploy 과정에서 pull 받아와 사용하는 방식이다.
- `sudo docker compose pull` 을 통해 이미지들을 한 번에 다운받아와 사용하고 싶으면 `docker-compose.yml` 파일의 스크립트도 아래와 같이 변경해주어야한다.

```yaml
services:
  frontend:
    image: ${DOCKERHUB_USERNAME}/boolock_client_test:latest
    pull_policy: always
    ports:
      - '80:80'
      - '443:443'

  backend:
    image: ${DOCKERHUB_USERNAME}/boolock_server_test:latest
    pull_policy: always
    ports:
      - '3000:3000'
```

- deploy 과정에서, 로컬 내에서 이미지를 빌드해서 사용하는 것이 아니라 hub에서 pull 받아와 바로 사용하는 것이기 때문에 빌드할 때 걸리는 시간은 **22초**밖에 안된다.
    - 위 [[로컬 deploy 버전](https://www.notion.so/CICD-202e6df14c184d67a448e2d69ddd886b?pvs=21)](https://www.notion.so/CICD-202e6df14c184d67a448e2d69ddd886b?pvs=21)은 레이어 캐시가 되기에 11초밖에 안 걸린 것이지, 캐싱할 수 없다면 빌드 시간은 원래 총 **67초**가량 걸린다.
- docker hub에 올릴 이미지를 빌드하고 push하는 시간(build 과정)은 **1분 28초**가 걸렸다. (deploy에서 걸리던 빌드 시간이 여기서 적용되는 듯..)
- 해당 워크플로우는 build 과정에서 캐싱을 할 수 없다. (github actions의 워크플로우는 기본적으로 cicd를 돌리는 os 환경이 리셋되니)
    
    → 그래서 build 과정마다 docker 이미지 빌드시 레이어 캐싱을 할 수 없으니 1분 30초 가량의 시간이 계속 소요된다.
    
    ⇒ 그렇다면 build 과정에서도 캐싱할 수 있는 방법이 없을까? 라는 궁금증이 생겼고, github actions의 `docker/build-push-action@v4` 액션에서 docker image 빌드시 cache-from/to로 빌드 과정시 생긴 캐시를 가져오는 방식을 사용해보기로 했다.
    

## Docker Hub 사용하기 (캐싱o)

```yaml
name: dev ci/cd action

on:
  push:
    branches: ['dev']
  pull_request:
    branches: ['dev']

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2
        with:
          buildkitd-flags: --debug

      - name: Set BE .env
        run: |
          echo "MONGO_URI=${{ secrets.TEST_MONGO_URI }}"  > apps/server/.env
          echo "IS_LOCAL=false" >> apps/server/.env
          echo "SERVER_CORS_ACCEPT=${{ secrets.TEST_SERVER_CORS_ACCEPT }}" >> apps/server/.env
          echo "S3_ACCESS_KEY=${{ secrets.S3_ACCESS_KEY }}" >> apps/server/.env
          echo "S3_SECRET_KEY=${{ secrets.S3_SECRET_KEY }}" >> apps/server/.env
          echo "S3_BUCKET_NAME=${{ secrets.S3_BUCKET_NAME }}" >> apps/server/.env
          echo "NODE_ENV=production" >> apps/server/.env
      
      - name: Set FE .env
        run: |
          echo "VITE_SERVER_URL=${{ secrets.DEPLOY_VITE_SERVER_URL }}" > apps/client/.env
          echo "VITE_MIXPANEL_TOKEN=${{ secrets.VITE_MIXPANEL_TOKEN }}" >> apps/client/.env
          echo "VITE_STATIC_STORAGE_URL=${{ secrets.VITE_STATIC_STORAGE_URL }}" >> apps/client/.env

      - name: Login to Docker Hub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_ACCESS_TOKEN }}

      - name: Build and Push Base Image
        uses: docker/build-push-action@v4
        with:
          context: .
          file: Dockerfile.base
          push: true 
          tags: ${{ secrets.DOCKERHUB_USERNAME }}/base-image:latest
          cache-from: type=gha,scope=base-image
          cache-to: type=gha,mode=max,scope=base-image

      - name: Build and Push Frontend Image
        uses: docker/build-push-action@v4
        with:
          context: .
          file: apps/client/Dockerfile.test
          push: true
          tags: ${{ secrets.DOCKERHUB_USERNAME }}/boolock_client_test:latest
          cache-from: type=gha,scope=frontend
          cache-to: type=gha,mode=max,scope=frontend
          build-args: |
            DOCKERHUB_USERNAME=${{ secrets.DOCKERHUB_USERNAME }}

      - name: Build and Push Backend Image
        uses: docker/build-push-action@v4
        with:
          context: .
          file: apps/server/Dockerfile
          push: true
          tags: ${{ secrets.DOCKERHUB_USERNAME }}/boolock_server_test:latest
          cache-from: type=gha,scope=backend
          cache-to: type=gha,mode=max,scope=backend
          build-args: |
            DOCKERHUB_USERNAME=${{ secrets.DOCKERHUB_USERNAME }}

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Deploy with docker
        uses: appleboy/ssh-action@v0.1.6
        with:
          host: ${{ secrets.TEST_SSH_HOST }}
          username: ${{ secrets.TEST_SSH_USER }}
          password: ${{ secrets.TEST_SSH_PASSWORD }}
          port: ${{ secrets.TEST_SSH_PORT }}
          script: |
            cd boolock/refactor-web31-BooLock
            git fetch origin
            git checkout refactor/13
            git pull origin refactor/13

            echo "DOCKERHUB_USERNAME=${{ secrets.DOCKERHUB_USERNAME }}" > .env
            echo "${{ secrets.DOCKERHUB_ACCESS_TOKEN }}" | docker login -u ${{ secrets.DOCKERHUB_USERNAME }} --password-stdin

            sudo docker compose pull
            sudo docker compose up -d --force-recreate --remove-orphans
```

![image](https://github.com/user-attachments/assets/b4d02041-9a02-4215-989d-268813141c3a)

- 위 단계에서 말했던 `github actions의 **docker/build-push-action@v4** 액션에서 docker image 빌드시 cache-from/to로 빌드 과정시 생긴 캐시를 가져오는 방식` 으로 스크립트를 짜보았다.
- 처음에는 cache-from/to 타입을 registry로 하여 [Registry cache 방식](https://docs.docker.com/build/cache/backends/registry/)으로 시도했었다.

```yaml
      - name: Build and Push Frontend Image
        uses: docker/build-push-action@v4
        with:
          context: .
          file: apps/client/Dockerfile.test
          push: true
          platform: linux/amd64 
          tags: ${{ secrets.DOCKERHUB_USERNAME }}/boolock_client_test:latest
          cache-from: type=registry,ref=${{ secrets.DOCKERHUB_USERNAME }}/boolock_client_test:latest
          cache-to: type=registry,ref=${{ secrets.DOCKERHUB_USERNAME }}/boolock_client_test:latest
          outputs: type=docker
```

- 이런 방식이다.
- 이 코드에서는 cache-from/to type을 registry로 지정해두고, 이미지를 참조하는 방식으로 사용했는데, 내가 registry의 개념을 완전히 잘못 알고 있었다.
- registry라는 것이 단순히 docker hub의 이미지 저장 공간을 지칭하는 줄 알았으나, 사실 registry는 docker hub와는 별개로 완벽하게 프라이빗한 docker 저장소 역할을 하고 있었다.
- Docker Hub와 registry의 차이는 다음과 같다.

--- | Docker Hub (퍼블릭) | 프라이빗 레지스트리
-- | -- | --
접근성 | 전 세계 누구나 접근 가능 | 내부 네트워크에서만 접근 가능
보안 | 제한적 보안 (유료 제공) | 높은 보안 설정 가능 (TLS, 인증)
속도 | 인터넷 속도 의존 | 내부 네트워크에서 빠른 속도

- build-push-action 으로 push는 docker hub에다가 해두고, chche-from/to로 pull은 registry에서 받아오게 한 것이다.

![image](https://github.com/user-attachments/assets/d1f96081-156d-40d5-9fc6-205da0c49a47)

- 그래서 이런 오류가 계속 떴었다.
- 결국, 캐싱하는 방법이 registry타입 뿐 아니라 gha타입도 존재한다는 걸 [[공식문서](https://docs.docker.com/build/cache/backends/gha/)](https://docs.docker.com/build/cache/backends/gha/)에서 확인하였고 이를 활용하기로 하였다.

```yaml
      - name: Build and Push Frontend Image
        uses: docker/build-push-action@v4
        with:
          context: .
          file: apps/client/Dockerfile.test
          push: true
          tags: ${{ secrets.DOCKERHUB_USERNAME }}/boolock_client_test:latest
          cache-from: type=gha,scope=frontend-test
          cache-to: type=gha,mode=max,scope=frontend-test
```

- 그러나, 이렇게 수정하였으나 여전히 잘 동작하지 않았다.
- 잘 동작하지 않던 이유는 위 registry 같은 이유는 아니고, dockerfile에서 base-image를 docker hub에서 가져오던 `FROM ${DOCKERHUB_USERNAME}/base-image` 부분에서 401에러가 뜨던 것이다.

```yaml
      - name: Login to Docker Hub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_PASSWARD }}
```

- 난 base-image를 빌드하기 전부터, 위와 같이 docker에 로그인을 잘 해두었는데 왜 그런 오류가 났을까?
    - 그 이유는 바로 password를 token을 발급받아 설정해준 것이 아닌 진짜 그 계정의 비밀번호를 사용해서였다.
    - 외부에서 레포지토리의 접근을 위한 권한을 가지고 싶다면, account settings에서 read, write 권환을 가진 token을 새로 발급받아 로그인해주어야했다.
    - 그래서 DOCKERHUB_ACCESS_TOKEN 설정을 추가해주고 로그인을 이 토큰으로 시도하였고, 기대했던 캐싱동작이 잘 되었다.

- 캐싱 방식은 gha타입으로 하였다.
    - gha 타입은 github actions에서 레포지토리 자체에 있는 빌드 캐시를 사용할 수 있다.
    - 정확히는 GitHub Actions의 캐시 저장소(artifact) 및 cache API를 사용하는 것으로, 새로운 액션이 실행되어도 docker의 캐싱기능은 계속 동작한다.
- 총 소요시간은 **54초**가 걸렸으나, 해당 시나리오는 어느 레이어가 캐싱되었느냐에 따라 build step 소요 시간이 다르기에 총 소요시간이 일관되지는 않는다.
    - 그러나 전체 레이어가 캐싱되지 않는다고 해도 위 두번째 시나리오와 같은 시간대로 걸릴 것이다.

## 결론

- 3가지 버전 중 3번째 방식이 이후 버전관리나 확장성에 대비하여 docker hub를 사용하고, 캐싱기능도 있어 빌드 시간은 적기에 3번째 방식을 선택하였다.
- 브랜치에 따른 분리나, 코드의 설명은 [**해당 작업 pr 문서**](https://github.com/boostcampwm-2024/refactor-web31-BooLock/pull/16)에 좀 더 자세하게 적어두었다.

## +) 추가 트러블슈팅

- cicd deploy 과정에서 실행될 docker-compose.yml 코드를 아래와 같이 작성해두었다.

```yaml
// 이전 코드
    image: ${DOCKERHUB_USERNAME}/boolock_client_${TYPE}:latest
    pull_policy: always
    ports:
      - '80:80'
      - "${TYPE:-} == 'prod' ? '443:443' : ''"
```

- 여기서 아래와 같은 오류가 생겼다.

![image](https://github.com/user-attachments/assets/91c84ea6-afb9-4602-9805-e7fe6ff6a6f5)

- yaml 파일 코드를 작성할 땐 삼항연산자가 되지 않기 때문에 이런 오류가 났던 것이다.
- 원래는 docker-compose.yml 파일을 prod/test버전을 나누지 않고 env 설정에 따라 개방할 port를 달리해주려고 했으나 그러질 못 해 결국 docker-compose.yml 파일과 docker-compose.test.yml 파일을 분리하여 사용하였다.