### Branch

- main - dev(be/fe/통합 분리) - feat(feature)/bug 단위로 쪼개 구현

<p align="center"><image width="600px" src="https://github.com/user-attachments/assets/9d9d2066-3375-4582-803c-2df3eb2c318c"/></p>

```markdown
└ main
  └ dev
    ├ fe/dev
    │ ├ fe/feat/1
    │ └ fe/bug/2
    └ de/dev
      ├ be/feat/3
      └ be/bug/4
```

- feat는 서로의 기능이 겹치지 않는 선에서 작게 쪼개기 (conflict 방지)
- hotfix 및 chore은 main, dev에 긴급으로 생성 가능

### 커밋 컨벤션

- [커밋컨벤션](https://overcome-the-limits.tistory.com/entry/%ED%98%91%EC%97%85-%ED%98%91%EC%97%85%EC%9D%84-%EC%9C%84%ED%95%9C-%EA%B8%B0%EB%B3%B8%EC%A0%81%EC%9D%B8-git-%EC%BB%A4%EB%B0%8B%EC%BB%A8%EB%B2%A4%EC%85%98-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0#%EB%A9%94%EC%8B%9C%EC%A7%80-%EA%B5%AC%EC%A1%B0)
- 메세지는 작업 내용에 대해 최대한 자세히 작성한다.
    - ex) fix: 로그인 post api 연동했으나 실제 네트워크 요청이 안 가던 오류 해결