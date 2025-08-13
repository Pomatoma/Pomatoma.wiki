# 뽀마토마 사용 가이드

**뽀마토마**는 뽀모도로 기법을 활용한 루틴 관리 웹 서비스입니다.

사용자는 **공부 시간**, **휴식 시간**, **반복 횟수**를 설정하여 자동 반복되는 공부-휴식 루틴을 만들 수 있으며,  
알림 기능과 중도 **스킵/멈춤 기능**을 통해 효율적인 시간 관리를 할 수 있습니다.

_자세한 프로젝트 설명은 [위키 HOME](https://github.com/Pomatoma/Pomatoma/wiki)에서 확인하실 수 있습니다._

---

## 📌 메인 화면

> **메인 화면**에서 타이머 설정이 가능합니다.  
> 기본값은 공부 시간 50분, 쉬는 시간 10분이며, 각 시간을 **10분 단위**로 조절할 수 있습니다.

<img width="1087" height="957" alt="메인화면" src="https://github.com/user-attachments/assets/ba6d6b2f-2037-48b1-af0a-3100fe7a72a2" />

---

## ⏳ 타이머 실행 화면

> 메인 화면에서 **시작 버튼**을 누르면 타이머 실행 화면으로 전환됩니다.  
> 여기서 공부를 **중단**하거나 **일시정지**할 수 있습니다.

- **중단**: 메인 화면으로 돌아가며, 로그인한 유저라도 해당 기록은 저장되지 않습니다.
- **일시정지**: 타이머를 멈췄다가 다시 재개할 수 있습니다.

<img width="1092" height="961" alt="공부타이머" src="https://github.com/user-attachments/assets/065d30ed-b5d1-4f03-b530-f2d45e2ae4b6" />

<img width="1079" height="960" alt="쉬는시간타이머" src="https://github.com/user-attachments/assets/7bde0723-bcff-450e-88dd-c4fe6398e6e1" />

> 공부 시간에는 **빨간 토마토**, 휴식 시간에는 **초록 토마토** 이미지를 사용하여 시각적으로 구분합니다.

---

## 📊 리포트 (공부 기록 확인)

- 리포트는 **GitHub 잔디**에서 영감을 받아 제작되었습니다.
- 로그인한 유저만 모달(팝업) 형태로 접근 가능합니다.
- 기준: 현재 날짜를 포함한 **1년 간의 공부 기록** 표시
- **기록 기준**: 루틴 1회 완료 시 1회 카운트

**토마토 색상별 공부 횟수**
| 횟수 | 표시 |
|------|------|
| 0 또는 기록 없음 | 빈칸 |
| 1~3회 | 🟢 초록 토마토 |
| 4~6회 | 🟡 노란 토마토 |
| 7회 이상 | 🔴 빨간 토마토 |

<img width="928" height="575" alt="리포트 팝업" src="https://github.com/user-attachments/assets/2ac09431-e6b3-4d09-aaa0-fa77dea67b03" />

---

## 👤 회원가입 및 로그인

### 1. 회원가입 절차
1. **회원가입 버튼 클릭**
2. 이름, 이메일, 비밀번호 입력
3. 비밀번호 확인 필드에 동일한 비밀번호 입력
4. ‘회원가입’ 버튼 클릭 시 계정 생성

> 이메일 형식이 올바르지 않거나, 비밀번호가 조건에 맞지 않을 경우 안내 메시지가 표시됩니다.

<img width="1084" height="962" alt="회원가입화면" src="https://github.com/user-attachments/assets/6ac4d983-6ea0-4dae-8b3a-b421884ad52d" />

---

### 2. 로그인 절차
1. 로그인 화면에서 **이메일**과 **비밀번호** 입력
2. ‘로그인’ 버튼 클릭
3. 성공 시 메인 화면으로 이동하며, 상단에 토스트 알람 표시

<img width="1087" height="968" alt="로그인화면" src="https://github.com/user-attachments/assets/128bb6a7-3293-49c1-a0ce-8f526052c67a" />

---

### 3. 비밀번호 재설정
1. 로그인 화면에서 ‘비밀번호를 잊으셨나요?’ 클릭
2. 가입 시 입력한 **이름**과 **이메일** 입력
3. 확인 후, 재설정 링크가 이메일로 발송됨
4. 이메일 내 링크 클릭 → 새 비밀번호 입력 후 저장

<img width="1081" height="952" alt="비밀번호재설정" src="https://github.com/user-attachments/assets/8bd08718-d91e-4dc5-afc8-26dd8dadcaba" />
<img width="734" height="391" alt="재설정이메일" src="https://github.com/user-attachments/assets/954e0fee-e92a-4d5f-9355-051919b150b6" />
<img width="388" height="293" alt="재설정화면" src="https://github.com/user-attachments/assets/2a1e3e79-a64f-4ee8-8e53-8185ee53c8f2" />

---

### 🔔 회원가입 / 로그인 시 Toast 알람
![Toast알람gif](https://github.com/user-attachments/assets/7a813acf-2cc1-4007-9d9c-413a76e71c29)

---
