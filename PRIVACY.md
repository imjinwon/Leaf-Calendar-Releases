# Leaf Calendar · 개인정보 안내 / Privacy notice

[한국어](#한국어) · [English](#english)

## 한국어

Windows용 1.14.6 및 1.14.7 · [사용 안내로 돌아가기](README.md)

설치본 설명서의 개인정보 처리방침 링크가 열리지 않을 때 이 안내를 참고한다. 아래 내용은 현재 앱의 데이터 처리와 사용자가 선택할 수 있는 설정을 설명한다.

### 내 PC와 Google 계정

- **Google 없이 사용**을 선택하면 Google에 로그인하지 않고 이 PC에 일정과 할 일을 저장한다. 업데이트 확인, 날씨와 오류 보고는 별도 설정이다.
- **Google을 연결**하면 선택한 계정의 일정과 할 일을 Google 서비스에서 가져온다. Google 캘린더나 할 일에 저장한 변경 사항은 해당 계정에 반영된다. 일정 동기화는 앱과 Google 사이에서 이루어진다.
- 앱은 로그인 정보, 일정 캐시와 내 PC 일정 파일을 Windows 사용자별 저장 공간에 보관한다. 해당 파일은 Windows 데이터 보호 기능으로 암호화한다. 바탕화면에 표시되는 일정은 주변 사람이나 화면 공유 상대에게 보일 수 있다.
- 계정 **연결 해제** 시 앱은 Google 접근 권한 해제를 요청하고 이 PC에서 해당 계정의 로그인 정보와 일정 캐시를 삭제한다. 내 PC 일정과 다른 계정의 데이터는 유지한다. 프로그램을 제거하면 내 PC에만 저장한 일정도 삭제되므로 주의한다.

### 네트워크를 사용하는 기능

| 기능 | 전송 대상 및 항목 | 선택 방법 |
| --- | --- | --- |
| 업데이트 확인 | 업데이트 서버에 앱 버전을 보내고 새 버전과 패치를 확인한다. | 설정에서 업데이트 확인을 끌 수 있다. |
| 오류 보고 | 동의한 경우 개발자의 Google Apps Script로 익명 설치 식별자, 앱·OS 버전, 언어, 시각, 오류 메시지, 오류 발생 위치와 최근 기록을 전송한다. 보고 내용은 Google 스프레드시트에 저장한다. | 설치할 때 선택하거나 설정에서 끈다. 전송을 끄면 이후 보고를 중단한다. |
| 날씨 | Open-Meteo에 검색한 도시 이름 또는 선택한 위치의 좌표와 시간대를 보낸다. | 날씨 기능을 끈다. |

### 사용 통계 (기본값 꺼짐)

1.14.6에서는 설정에서만 동의할 수 있다. 1.14.7에서는 설치 중 사용 통계 전송을 선택하거나 **설정 → 사용 통계 보내기**를 체크하고 저장한 경우에만 개발자의 Google Apps Script를 거쳐 비공개 Google Sheets에 다음 항목을 보낸다.

- 1.14.7 추가 항목 — 동의 후 첫 활동일 여부와 Google 로그인 성공 횟수(재연결 포함). 설치 중 동의한 경우에만 설치 완료와 첫 실행도 집계한다.
- 한국 기준 날짜, 무작위 설치 번호, 앱 버전, 언어
- Google 연결, 다크 테마, 다중 모니터, 일정 목록, 날씨 사용 여부
- 날짜 보기, 검색, 일정 추가, 할 일 추가, 설정 창을 연 횟수. 창을 열었다가 취소한 경우도 포함한다.

사용 통계에는 이메일, 일정과 할 일의 내용, 검색어, 위치를 포함하지 않는다. 설치 번호로 같은 날의 집계를 갱신하고 여러 날에 걸쳐 사용한 설치 수를 계산한다. 1.14.7에서는 설치 직후와 첫 실행 때 별도로 보고하며 신규 활성과 전날 대비 재방문율을 계산한다. 1.14.6의 동의는 새 버전으로 승계하지 않는다. 동의 전 기록은 소급하지 않는다. 변경된 일별 합계를 약 30분 간격으로 보내며 최근 35일치를 보관한다.

체크를 해제하고 저장하면 이후 전송이 멈추고 PC에서 설치 번호와 미전송 기록을 지운다. 이전에 보낸 기록은 보관 기간이 지나면 삭제된다. 다시 켜면 새 번호를 발급한다.

### 공개 문의 시 주의사항

[GitHub Issues](https://github.com/imjinwon/Leaf-Calendar-Releases/issues)는 공개 게시판이다. 개인 일정, 실명, 이메일, 인증 정보, 원본 로그와 개인 화면 캡처를 게시하지 않는다. 개인정보 관련 문의 시에도 구체적인 개인정보는 적지 않고 문의 유형만 남긴다.

## English

Leaf Calendar 1.14.6 and 1.14.7 for Windows · [Back to the guide](README.md#english)

Use this notice if the privacy link in the bundled guide does not open.

### Your PC and Google account

- **Use without Google** saves events and tasks on this PC without a Google sign-in. Update checks, weather, and error reporting each have their own settings.
- **Connecting Google** lets the app fetch events and tasks from the account you select. Changes you save to Google Calendar or Google Tasks sync directly between the app and Google.
- The app stores sign-in data, cached events, and local calendar files under your Windows user profile. It encrypts these files using Windows Data Protection. People who can see your desktop, including during screen sharing, may see your events.
- **Disconnect** asks Google to revoke access and removes that account’s sign-in data and cached events from this PC. Local events and other accounts stay in place. Uninstalling the app also removes events stored only on this PC.

### What leaves your PC

| Feature | Data and destination | Your options |
| --- | --- | --- |
| Update checks | The app sends its version number to the update server to look for new releases and patches. | Turn off update checks in Settings. |
| Error reports | With your consent, the app sends an anonymous installation ID, app and OS versions, language, timestamp, error message, stack trace, and recent log entries to the developer’s Google Apps Script. Reports are stored in Google Sheets. | Opt in during setup. Turning reporting off in Settings stops future reports. |
| Weather | Open-Meteo receives the city name you search for or the coordinates and time zone of the location you select. | Turn off weather in Settings. |

### Usage statistics (off by default)

Version 1.14.6 only supports opting in through Settings. In version 1.14.7, if you opt in at installation or turn on **Settings → Share usage statistics** and save, the app sends the following data to the developer’s private Google Sheet through Google Apps Script.

- Added in 1.14.7 — installation and first launch if you opted in at setup, successful Google logins including reconnections after consent, and whether this is the first active day after consent
- Date in Korea, random installation ID, app version and language
- Whether you use a Google connection, dark theme, multiple monitors, the agenda or weather
- How often you open day view, search, new event, new task and settings. Opening a window counts even if you cancel.

These reports exclude email addresses, event and task contents, search terms and location. The ID lets us update daily totals and count active installations across days. Version 1.14.7 reports setup and first launch separately. We calculate new activity and next-day retention. Consent from 1.14.6 is not carried over. Earlier activity is not reported retroactively. The app sends changed totals roughly every 30 minutes. We keep the most recent 35 days.

Uncheck the option and save to stop sending reports and remove the local ID and unsent counts. Earlier reports expire on schedule. Turning sharing on again creates a new ID.

### Posting a question

[GitHub Issues](https://github.com/imjinwon/Leaf-Calendar-Releases/issues) is public. Leave out real names, email addresses, private events, credentials, raw logs, and screenshots showing personal information. For privacy questions, describe the type of problem without posting the data itself.
