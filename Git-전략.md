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