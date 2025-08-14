# 뽀마토마 Dev 실행 가이드

본 문서는 프로젝트를 `clone`하여 로컬 환경에서 개발 환경을 구성하고 실행하는 방법을 안내합니다.  
사용자 사용법은 [뽀마토마 사용 가이드](https://github.com/Pomatoma/Pomatoma/wiki/%EB%BD%80%EB%A7%88%ED%86%A0%EB%A7%88(Pomatoma)-%EC%82%AC%EC%9A%A9-%EA%B0%80%EC%9D%B4%EB%93%9C)를 참고해주세요.

---

## 1. 사전 준비

- **필수 설치 프로그램**
  - Git `>= 2.x`
  - Node.js `>= 20.x`
  - npm 또는 yarn _**(npm 권장)**_
- **권장 개발 환경**
  - OS: macOS, Linux, Windows 10+
  - IDE: VS Code  

---

## 2. 프로젝트 클론

```bash
git clone https://github.com/Pomatoma/Pomatoma.git
cd Pomatoma
````

---

## 3. 환경 변수 설정

1. root에 `.env` 파일 생성

   ```env
   VITE_FIRBASE_API_KEY="FIRBASE_API_KEY"
   VITE_FIRBASE_AUTHDOMAIN="FIRBASE_AUTHDOMAIN"
   VITE_FIRBASE_PROJECT_ID="FIRBASE_PROJECT_ID"
   VITE_FIRBASE_STORAGE_BUCKTET="FIRBASE_STORAGE_BUCKTET"
   VITE_FIRBASE_MESSAGE_SENDER_ID="FIRBASE_MESSAGE_SENDER_ID"
   VITE_FIRBASE_APP_ID="FIRBASE_APP_ID"
   VITE_FIRBASE_MEASUREMENT_ID="FIRBASE_MEASUREMENT_ID"
   VITE_FIRBASE_DATABASE_URL="FIRBASE_DATABASE_URL"
   ```

---

## 4. 의존성 설치

```bash
npm install
# 또는
yarn install
```

---

## 5. 개발 서버 실행

```bash
npm run dev
```

* 기본 접속 URL: [http://localhost:5173/](http://localhost:5173)

---

## 6. 기타 명령어

* **빌드**

  ```bash
  npm run build
  ```
* **테스트**

  ```bash
  npm run test
  ```

---

## 7. 문제 해결 (FAQ)

- 추가 예정

---

## 8. 참고 자료

* [[공식 위키](https://github.com/Pomatoma/Pomatoma/wiki)](https://github.com/Pomatoma/Pomatoma/wiki)
