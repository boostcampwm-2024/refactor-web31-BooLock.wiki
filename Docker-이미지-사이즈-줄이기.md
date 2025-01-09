[[노션 정리]](https://laced-riverbed-47c.notion.site/Docker-cd19055381d64fe0b54a3e65843689c5?pvs=4)

## 줄이기 전

참고: [docker 코드 해석과 수동 배포 방식](https://www.notion.so/docker-42c725a845ad4d4bb99fb71de7522e17?pvs=21)

![image](https://github.com/user-attachments/assets/8f89bcb1-62e5-414f-8d08-17ade075f175)

- 현재 BooLock 프로젝트 docker 이미지 사이즈이다.
- base 이미지는 pnpm 패키지 매니저를 사용하고 있기에, pnpm 패키지 매니저를 설치하고, 프론트엔드와 백엔드가 공통적/개별적으로 사용하는 라이브러리들을 pnpm 캐시에 저장해주어 base 이미지를 사용하는 이미지들이 라이브러리 설치를 캐시에 저장되어있는 정보를 가지고 오프라인으로 빠르게 설치할 수 있게 도와주는 역할을 하기에 이미지 크기가 크다.
- frontend는 base 이미지에 있는 정보들을 그대로 가져온 채 배포 된 것이 아니라, **멀티 스테이지 빌드**로 배포 파일을 만드는 역할을 하는 빌드 스테이지와 배포 스테이지를 분리하여 최종적으로 배포하는 스테이지 이미지의 사이즈를 대폭 줄일 수 있었다.
    - 그래서 배포된 이미지 크기가 59.4MB이다.
- 반면에, backend는 base 이미지에 있는 파일들을 그대로 가져오고, 라이브러리들이 깔려있는 상태 그대로 배포가 된 상태라 사이즈가 631MB로 큰 편이다.
    - 물론 백엔드는 프론트엔드처럼 정적파일을 만들어 배포할 수 없고, 동작하기 위해선 라이브러리가 필요하기에 사이즈가 큰 것은 어쩔 수 없다.
    - 허나 비교적 종속성이 복잡하지 않고 단순한 서버 라이브러리인 node.js+express로 개발하였고, 백엔드 규모 자체도 크지 않은 프로젝트이기에 적정 사이즈는 200~400MB 사이라고 생각하였기에 줄일 필요가 있다고 생각했다.

    
    ```dockerfile
    FROM base-image AS backend-build
    
    WORKDIR /app/apps/server
    
    COPY ./apps/server .
    COPY --from=base-image /app/packages /app/packages
    
    RUN pnpm install --offline --frozen-lockfile
    RUN pnpm swagger-auto
    RUN pnpm run build
    
    CMD ["pnpm", "run", "start"]
    ```
    

    - 이전의 코드를 보면 배포에서는 필요 없는 swagger 명령어도 사용하고 있고, run build를 해놓고 막상 cmd 실행 명령어는 run start로 해뒀다. *~~(진짜 바본가?)~~*
        - build로 만들어진 dist 파일을 실행할 때 계속 오류가 났었고, 프로젝트의 완성이 급했기에 이렇게 정리도 제대로 안 한 상태로 배포를 해두고 있었던 것이다…
    - **도커 사이즈를 줄일 수 있는 방법을 알아보고 백엔드 사이즈를 400MB대로 줄이는 것을 목표로 한다.**

## Docker 이미지 사이즈 줄이는 방법

### [멀티 스테이지 빌드](https://docs.docker.com/build/building/multi-stage/)

![image (1)](https://github.com/user-attachments/assets/358ba8a1-cb68-4a05-b45a-e69114806520)

- 멀티 스테이지 빌드는 Dockerfile 내에서 레이어들을 여러 단계(이미지)로 분리하여, 최종 이미지를 실행할 때 필요한 중간 과정들을 최종 단계(이미지)에서는 포함시키지 않아 실제 실행되는 최종 이미지의 사이즈를 간소화할 수 있다.
- 멀티 스테이지 빌드는 프론트엔드 이미지를 만들 때 사용한 방법이다.

```dockerfile
FROM base-image AS frontend-build
WORKDIR /app/apps/client
COPY ./apps/client .
COPY --from=base-image /app/packages /app/packages
RUN pnpm install --offline --frozen-lockfile
RUN pnpm run build

FROM nginx:alpine AS frontend
COPY --from=frontend-build /app/apps/client/dist /usr/share/nginx/html
COPY /apps/client/nginx.conf /etc/nginx/conf.d/default.conf
COPY /apps/client/ssl /etc/nginx/ssl

RUN chmod -R 755 /usr/share/nginx/html
RUN chmod 644 /etc/nginx/ssl/fullchain.pem
RUN chmod 600 /etc/nginx/ssl/privkey.pem
RUN chown -R nginx:nginx /usr/share/nginx/html /etc/nginx/ssl

EXPOSE 80 443
CMD ["nginx", "-g", "daemon off;"]
```

- 프론트엔드 Dockerfile을 보면 frontend-build 이미지에서는 종속성도 설치하고, 빌드파일도 만든다. ⇒ 종속성으로 인해 이미지 크기가 크다.
- 하지만 이후 단계인 frontend 이미지에서 frontend-build에서 만든 빌드파일만 가져오고, 이외의 nginx 실행을 위해 필요한 파일들만 로컬에서 복사한 뒤 해당 이미지를 최종적으로 실행한다.
    
    ⇒ 최종적으로 사용하는 frontend 이미지에는 종속성도 없고, FROM이 nginx이다 보니 node 기반도 아니고, 정적파일인 빌드파일만 가져와서 실행시키기 때문에 빌드 사이즈가 작다.
    
- 공식문서를 읽어보면 이전 단계의 이미지들을 사용하려면 `--from=0` 처럼 단계의 순서를 써줘도 되고 위의 코드처럼 `FROM ... AS frontend-build` 처럼 `AS` 를 사용하여 단계에 이름을 붙여 `--from=frontend-build` 같이 사용해도 된다.

### 작은 BASE 이미지 사용

- docker에서 base 이미지는 `FROM node` 처럼 docker 이미지를 생성할 때 배경이 되는 이미지를 말한다. 보통 컨테이너 환경에서 실행되는 애플리케이션을 위한 운영 체제나 런타임 환경들의 기본 세팅이라고 생각하면 된다.
- 이런 base이미지에는 `alpine` 이나 `slim` 같은 경량이미지가 존재해 경량이미지를 이용하여 이미지 사이즈를 줄일 수 있다.

### 명령어 체이닝(레이어 줄이기)

```dockerfile
RUN chmod -R 755 /usr/share/nginx/html
RUN chmod 644 /etc/nginx/ssl/fullchain.pem
RUN chmod 600 /etc/nginx/ssl/privkey.pem
RUN chown -R nginx:nginx /usr/share/nginx/html /etc/nginx/ssl
```

- 이렇게 4줄짜리 명령어가 있으면

```dockerfile
RUN chmod -R 755 /usr/share/nginx/html \
    chmod 644 /etc/nginx/ssl/fullchain.pem \
    chmod 600 /etc/nginx/ssl/privkey.pem \
    chown -R nginx:nginx /usr/share/nginx/html /etc/nginx/ssl
```

- 명령어를 이렇게 한 줄로 합쳐주는 것이다.
- Docker에서는 명령어 한 줄이 한 개의 레이어가 되고, 각각의 레이어로 존재해 실행되다보니 실행시간과 docker 이미지의 사이즈가 커지는 것이다. 레이어를 줄이는 것만으로도 사이즈를 줄일 수 있다.
- **물론 레이어를 무작정 합친다고 좋은 것은 아니다.**
    - Docker에는 레이어를 캐싱하는 기능이 있다.
    - 그래서 무작정 명령어들을 한 줄로 합치다가 소스코드의 수정이 생겨 캐싱할 수 없는 상황이 생긴다면, 같은 줄에 있는 소스코드에 변경이 없는 명령어들도 다시 재실행이 된다.

### .dockerignore 활용

- 빌드 컨텍스트에서 제외해야할 파일/디렉토리를 지정할 수 있는 파일이다. *~~(그냥 gitignore)~~*
- 빌드 컨텍스트에 포함되지 않으면 `COPY`나 `ADD` 명령어를 써도 해당 파일을 가져올 수 없다.
- docker 빌드에서 불필요한 파일을 미연에 방지할 수 있다.

### 레이어 캐시 활용

- 위에서 얘기했던 대로 Docker에는 레이어를 캐싱하는 기능이 있다.
- 동작하는 프로세스는 다음과 같다.

```dockerfile
COPY src /app/src  ··· 1
COPY package.json package-lock.json /app/  ··· 2
RUN npm install  ··· 3
```

- 레이어들이 이런 식으로 이루어져 있다고 치자
    - 만약 1번줄의 소스코드에서 변경사항이 없으면 이전 캐시를 재사용하고, 2번줄의 소스코드에서 변경사항이 있을 시 캐시가 무효화되며 2, 3번줄 레이어들이 다시 재실행된다.
    - 만약 1번줄에서부터 소스코드에서 변경이 있으면 1번줄을 포함한 그 하위에 있는 모든 레이어들의 캐시가 무효화되고 다시 재실행된다.
- 이렇게 상단에 있는 레이어의 캐시가 무효화되면 하단에 있는 레이어들마저 전부 무효화가 되기 때문에 캐시를 잘 활용하기 위해서는 레이어의 순서가 중요하다.

```dockerfile
COPY package.json package-lock.json /app/
RUN npm install

COPY . /app/   # 위 레이어들에 비해 변경이 잦음.
```

- 그렇기에 이런식으로, 비교적 변경사항이 적은 소스파일들을 이용하는 명령어들은 상단에 두고, 변경사항이 많은 소스파일들을 이용하는 명령어들은 하단에 두어야한다.

### Production Dependencies만 설치하기

- pnpm 혹은 npm 패키지 매니저를 이용해서 종속성을 설치할 경우 `--production`옵션을 사용하면 production dependencies만 설치할 수 있다.
- 이전 코드에서는 `RUN pnpm install --offline --frozen-lockfile` 이렇게 `--production`옵션 없이 설치하였기에, `devDependencies` 까지 설치되어 백엔드 컨테이너를 실행할 때 필요없는 종속성도 같이 올라가 이미지가 커진 것이었다.

## Docker 이미지 줄이기

### Backend

**Before**

```dockerfile
FROM base-image AS backend-build

WORKDIR /app/apps/server

COPY ./apps/server .
COPY --from=base-image /app/packages /app/packages

RUN pnpm install --offline --frozen-lockfile
RUN pnpm swagger-auto
RUN pnpm run build

CMD ["pnpm", "run", "start"]
```

**After**

```dockerfile
FROM base-image AS backend-build

WORKDIR /app/apps/server
COPY ./apps/server .

RUN pnpm install --offline --frozen-lockfile && \
  pnpm run build

FROM node:20-alpine AS backend

WORKDIR /app/apps/server
COPY --from=backend-build /app/packages ./packages
COPY --from=backend-build /app/apps/server/package.json /app/pnpm-workspace.yaml /app/apps/server/.env ./
COPY --from=backend-build /app/apps/server/node_modules ./node_modules
COPY --from=backend-build /app/apps/server/dist ./dist

RUN npm install -g pnpm && pnpm prune --prod

CMD ["pnpm", "start"]
```

- **멀티 스테이지 빌드**를 이용했다.
    - `backend-build` 에서는 `base-image` 에서 `RUN pnpm fetch` 를 통해 의존성들을 캐싱해둔 걸 `node_modules`를 만들어 다운받고, dist 빌드 파일을 만드는 역할을 한다.
        - `RUN pnpm swagger-auto` 는 없앴다. 실제 배포환경에서는 스웨거 문서를 띄우지 않기에 백엔드 `app.ts` 파일 내 코드를 수정하여 `NODE_ENV=production` 일 경우에만 `api/docs` 라우팅이 가능하게 해두어서 스웨거 docs 폴더를 생성할 필요가 없어졌다.
    - 이후 최종 이미지인 `backend`에서는 앞선 `backend-build` 스테이지에서 만든 `node_modules` 폴더와 `dist` 폴더를 복사해오고, `pnpm prune --prod` 명령어를 이용하여 `devDependencies` 의존성들을 모두 정리해준다.
        
        ⇒ 이렇게 함으로써 최종이미지에서는 production 의존성들만 사용하며 프로그램이 돌아가서 이미지 크기를 줄일 수 있다.

<details>
  <summary>여기서 약간의 고민사항이 있었다.</summary>
<div markdown="1">

### 패키지 재설치 vs 패키지 복사 후 정리
            
- 최종적인 `backend` 이미지는 `base-image`를 사용하지 않고 아예 `node:20-alpine`으로 새로운 이미지를 만드는 것이고 단순히 다른 스테이지에서 파일들만 복사해올 수 있는 것이기에, 이전에 설치했던 라이브러리들을 복사하거나 설치하지 않고도 사용할 수 있는 방법은 없다.
- 그래서 소스파일에서 package.json 파일만 복사해와 다시 production dependencies를 재설치를 해줄지, 아니면 아예 이전 `backend-build` 이미지에서 `node_modules` 폴더를 복사해오고 devDependencies를 삭제해줄지 고민했다.

```dockerfile
COPY --from=backend-build /app/apps/server/node_modules ./node_modules

RUN npm install -g pnpm && pnpm prune --prod
```

- 최종적으로는 `backend`이미지는 이렇게 `backend-build` 이미지에서 `node_modules` 폴더를 복사해오고 `pnpm prune --prod` 명령어를 이용하여 `devDependencies` 패키지들은 삭제하는 방식으로 구현하였다.
- 최종적인 이미지 사이즈가 두 방식 모두 비슷하다면, shared size가 큰 것이 나을 것이라고 생각하여 후자를 선택했다. (전자는 새로 설치되는 라이브러리들의 사이즈가 전부 unique size로 측정)
</div>
</details>

### frontend

**Before**

```dockerfile
FROM base-image AS frontend-build
WORKDIR /app/apps/client
COPY ./apps/client .
COPY --from=base-image /app/packages /app/packages
RUN pnpm install --offline --frozen-lockfile
RUN pnpm run build

FROM nginx:alpine AS frontend
COPY --from=frontend-build /app/apps/client/dist /usr/share/nginx/html
COPY /apps/client/nginx.conf /etc/nginx/conf.d/default.conf
COPY /apps/client/ssl /etc/nginx/ssl

RUN chmod -R 755 /usr/share/nginx/html
RUN chmod 644 /etc/nginx/ssl/fullchain.pem
RUN chmod 600 /etc/nginx/ssl/privkey.pem
RUN chown -R nginx:nginx /usr/share/nginx/html /etc/nginx/ssl

EXPOSE 80 443
CMD ["nginx", "-g", "daemon off;"]
```

**After**

```dockerfile
FROM base-image AS frontend-build

WORKDIR /app/apps/client
COPY ./apps/client .
RUN pnpm install --offline --frozen-lockfile &&\
  pnpm run build

FROM nginx:alpine AS frontend

COPY /apps/client/nginx.conf /etc/nginx/conf.d/default.conf
COPY /apps/client/ssl /etc/nginx/ssl
RUN chmod 644 /etc/nginx/ssl/fullchain.pem &&\ 
  chmod 600 /etc/nginx/ssl/privkey.pem &&\ 
  chown -R nginx:nginx /usr/share/nginx/html /etc/nginx/ssl

COPY --from=frontend-build /app/apps/client/dist /usr/share/nginx/html/
RUN chmod -R 755 /usr/share/nginx/html 

EXPOSE 80 443
CMD ["nginx", "-g", "daemon off;"]
```

- 프론트엔드 이미지는 이미 멀티 스테이지 빌드로 이루어져 있었기에 애초에 사이즈 자체가 작은 편이었다.
- 그래서 레이어수를 줄이고, 캐싱 구조를 조금 개선시키는 방향으로 수정하였다.
- 백엔드 이미지와 마찬가지로 분리되어있던 pnpm 명령어 실행 레이어를 `RUN pnpm install --offline --frozen-lockfile && pnpm run build` 이렇게 한 레이어로 합쳐주었다.
- 최종 이미지인 `frontend`이미지에서는 nginx관련 파일들을 먼저 복사해오고 권한을 부여해주고, 이후 dist 빌드 파일을 복사해와 권한을 부여해준 후 최종실행을 하는 것으로 구조를 바꿔 변경사항이 적은 nginx파일들은 계속 캐시를 사용할 수 있게 했다.

### 사이즈 비교

**이미지 크기**

- before
![image](https://github.com/user-attachments/assets/278195bb-19f1-4c3e-825d-4625fb975965)
    
- after
![image](https://github.com/user-attachments/assets/01cc2508-19f4-4cc6-8951-5379609b6e8b)
    
- `backend`이미지는 631MB -> **266MB**로 줄었고, `frontend`이미지는 59.4MB -> **51.6MB**로 줄었다
    
    ⇒ 목표로 잡았던 **`backend`이미지 사이즈 400MB대로 줄이기**는 성공하였다.
    

**빌드 시간**

- before
    
![image](https://github.com/user-attachments/assets/10277ea0-573e-4187-8afe-d31c62e89fcf)

    
- after
    
![image](https://github.com/user-attachments/assets/8916f55b-b5ad-435d-9b07-68c11a53aad9)
    
- `backend` 이미지 실행까지 스테이지가 한 단계 늘었고, 그만큼 레이어수도 늘어나서 최종적인 빌드 시간 7초 가량 늘었다. *~~(하지만 사이즈는 1/3로 줄였으니... 괜찮지 않나..?)~~*

## 참조

https://f-lab.kr/insight/docker-container-optimization-20240628

https://docs.docker.com/build/building/multi-stage/

https://docs.docker.com/build/building/best-practices/