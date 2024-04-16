🥑 : yarn

### ⛑ 1. json-server 설치  
`npm install json-server`   
🥑 `yarn add json-server`

<br/>

### ⛑ 2. json 파일 생성
ex) `subscribeNewsData.json` 

<br/>

### ⛑ 3. 생성한 json 파일의 초기 구조 설정  
 ex)

```js
  {
    "subscriptions": []
  }
```
<br/>

### ⛑ 4. json-server 실행

`npx json-server db.json`  
ex) `npx json-server ./src/json/subscribeNewsData.json`  

![image](https://github.com/codesquad-members-2024/fe-newsstand/assets/96780693/63a22d80-b224-4fce-8690-1dd50900efcf)

`http://localhost:3000/subscriptions` 주소를 통해 구독 데이터에 접근할 수 있다.  

💡 json-server를 자주 사용한다면,  
package.json의 scripts 부분에 json-server를 실행하는 명령어를 추가하여 쉽게 서버를 시작할 수 있다.  

```json
"scripts": {
  "start-json-server": "json-server --watch db.json"
}
```
🥑 `yarn start-json-server`  
`npm run start-json-server`  

<br>

### 🔧 VSC Live Server 자동 렌더링 비활성화 셋팅   

[🔎](https://kku-jun.tistory.com/47)   
`subscribeNewsData.json` 파일이 갱신될 때 마다 화면이 재 렌더링 되는 걸 해결할 수 있다.   
<img src="https://github.com/codesquad-members-2024/fe-newsstand/assets/96780693/888075c5-f6cf-4cb3-a611-4430752b76eb" width="500"/>  

