
### ✒ 3초에 한 번씩 롤링되는 뉴스 데이터를 크롤링 해오려는데 중복된 데이터를 받아오는 경우 
 
contentsHeader(뉴스 헤드라인 내용)을 기준으로 중복을 제거해줬다.

   <br>

### ✒ setInterval 실행 시 데이터가 10개면 반복을 멈춰야 하는 조건

  ```js
  if (allResultDatas.length === 10) {
    break; // 반복 종료
  }
  ```

  setInterval 내에서 비동기 작업을 처리할 때,  
그 작업들이 완료되기 전에 setInterval의 다음 반복이 시작될 수 있었다.

  🔽

  ```js
  if (allResultDatas.length >= 10) {
    break; // 반복 종료
  }
  ```

  <br>

### ✒ document.getElementsByClassName 메서드를 사용할 때 .appendChild()가 적용이 안됐다.

  .appendChild()는 단일 노드(요소)에만 적용될 수 있다.

  document.getElementsByClassName 메서드는 단일 요소가 아니라 HTMLCollection을 반환한다. HTMLCollection은 유사 배열 객체로, 조건에 맞는 모든 요소를 배열 형태로 반환.

  따라서, .appendChild() 메서드는 HTMLCollection에 직접 적용될 수 없었다.

  ```js
  document.getElementsByClassName('nav-container').appendChild(container);
  ```

  🔽

  ```js
  document.getElementsByClassName('nav-container')[0].appendChild(container);

  document.getElementById('nav-container').appendChild(container);
  ```
  <br>

### ✒ CSS 선택자 중 nth-child(N) = 부모안에 모든 요소 중 N번째 요소

  요소를 하나하나 지정하지 않고도 배수로도 선택 할 수 있었다.

  ```css
  ul.press-logo-container > li:nth-child(6n) {
    border-right: solid 1px #d2dae0; /* 6의 배수 아이템에 오른쪽 테두리 적용 */
  }
  ```

  <br>

### ✒ innerHTML은 함수처럼 사용이 아니라, 할당해야 한다.

  ```js
  target.innerHTML(navHtml);
  ```

  🔽

  ```js
  target.innerHTML = navHtml;
  ```

  <br>

### ✒ 이벤트 버블링과 상위 태그 노드

  ```html
  <div id="angle-right">
    <i class="fi fi-rr-angle-right"></i>
    화살표를 클릭했을 때 해당 태그의 id값을 콜백 값으로 얻어오기 위해서 event.target을 사용했는데,
  </div>
  ```

  화살표 구조는 이렇고,

  `document.getElementById('angle-right')`에 click 이벤트를 지정해놨다.

  i 태그가 클릭 되어도, 이벤트 버블링으로 인해서 click이벤트가 실행되지만, 상위 div 태그의 id 속성 값을 가져오지 못했다.

  그래서 `event.target.parentNode` 를 사용하여 id값을 가져올 수 있었다.
  
  <br>

### ✒ [`Intl.DateTimeFormat`](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat)  
   : 언어에 맞는 날짜 및 시간 서식을 적용하기 위한 객체이다.

  ```js
  function dateCreate() {
    const date = new Date();
    const today = new Intl.DateTimeFormat('ko-KR', {
      dateStyle: 'medium',
      weekday: 'long', // 'narrow', 'short', 'long' 중 하나
      timeZone: 'Asia/Seoul',
    }).format(date);
  }
  ```

  🔽

  ```js
  function dateCreate() {
    const date = new Date();
    const today = new Intl.DateTimeFormat('ko-KR', {
      weekday: 'long', // 'narrow', 'short', 'long' 중 하나
      year: 'numeric',
      month: 'long',
      day: 'numeric',
      timeZone: 'Asia/Seoul',
    }).format(date);
  }
  ```
  <br>

### ✒ 요일을 가져올 때 오류 난 점

  dateStyle 옵션과 weekday 옵션을 함께 사용하는 것은 일부 브라우저나 환경에서 제한될 수 있다.

  `dateStyle` 옵션을 사용하면 년, 월, 일을 포함한 날짜의 전체 스타일을 지정하는 반면,

  `weekday`, `year`, `month`, `day` 등의 옵션을 직접 지정하면 더 세부적인 컨트롤이 가능합니다.  
   하지만, dateStyle과 이러한 세부적인 옵션들을 동시에 사용하려고 하면 충돌이 발생한다.

  <br>

### ✒ 템플릿 리터럴을 사용하여 HTML 문자열을 생성한 후 DOM에 추가하고 싶을 때

  생성한 문자열을 직접적으로 appendChild로 사용할 수는 없지만, `innerHTML` 속성이나 `insertAdjacentHTML` 메서드를 통해 간접적으로 DOM에 추가할 수 있다.

  이 방법들은 문자열을 HTML 요소로 파싱하고 해당 위치에 삽입해 준다.

  다만, innerHTML을 사용할 경우 기존에 해당 요소에 있던 내용을 대체하게 되므로,  
  새로운 요소를 추가하고자 할 때는 `insertAdjacentHTML`로 기존 내용을 유지하면서 지정된 위치에 새 HTML을 추가할 수 있다.

  (beforebegin, afterbegin, beforeend, afterend 중 속성 선택)

  - <b>beforebegin:</b>

    대상 엘리먼트의 바로 앞에, 즉 현재 엘리먼트가 속한 부모 엘리먼트의 자식으로 삽입되기 전에 위치.  
     예를 들어, 현재 엘리먼트가 `<p>` 태그라면, 이 옵션을 사용하면 `<p>` 태그 바로 앞에 새로운 내용이 추가.

  - <b>afterbegin:</b>

    대상 엘리먼트의 내부에서 가장 첫 번째 자식으로 삽입.  
     예를 들어, 현재 엘리먼트 내부에 여러 자식 엘리먼트가 있다면, 이 옵션을 사용하면 가장 첫 번째 자식 엘리먼트로 새로운 내용이 추가.

  - <b>beforeend:</b>

    대상 엘리먼트의 내부에서 가장 마지막 자식으로 삽입.  
     예를 들어, 현재 엘리먼트의 가장 마지막에 새로운 내용을 추가하고 싶을 때 이 옵션을 사용.

  - <b>afterend:</b>

    대상 엘리먼트의 바로 뒤에, 즉 현재 엘리먼트가 속한 부모 엘리먼트의 자식으로서, 현재 엘리먼트 다음에 위치.  
     예를 들어, 현재 엘리먼트가 `<p>` 태그라면, 이 옵션을 사용하면 `<p>` 태그 바로 뒤에 새로운 내용이 추가.

    ```js
    const pressNameHtml = `<li style="background-color:yellow">
          <a href="" target="_blank"></a>
        </li>`;

    const pressNameUlTarget = document.querySelector(`.nav-contents-container section1 ul`);
    // 기존 내용에 추가
    pressNameUlTarget.innerHTML += pressNameHtml;
    ```

    🔽 `insertAdjacentHTML` 사용

    ```js
    const pressNameHtml = `<li style="background-color:yellow">
          <a href="" target="_blank"></a>
        </li>`;

    const pressNameUlTarget = document.querySelector(`.nav-contents-container section1 ul`);
    // 'beforeend' 위치에 새 HTML 추가 (기존 내용 유지)
    pressNameUlTarget.insertAdjacentHTML('beforeend', pressNameHtml);
    ```

  - 여기서는 beforeend를 사용하여 ul 요소의 마지막 자식으로 새 li 요소를 추가하는 방식을 선택했다.
  - 이 방법을 통해 기존 내용을 유지하면서 새로운 내용을 추가할 수 있다.

  <br>

### ✒ 같은 뎁스(레벨)의 형제 요소를 찾기 위한 방법

  바로 nextSibling을 사용해서 모든 형제 요소를 찾은 뒤 적용하려고 했는데,

  ```js
  const activatedCategory = document.querySelector('.category');

  activatedCategory.nextSibling.forEach((e) => {
    e.classList.romove('category-select');
  });
  ```

  `nextSibling`은 단일 요소를 참조하기 때문에 forEach 메서드를 직접 사용할 수 없었다.

  🔽

  그렇기 때문에, 부모요소(`parentNode`)에서 모든 자식요소(`children`)를 가져와서 적용해야한다.

  ```js
  const activatedCategory = document.querySelector('.category');
  const siblings = Array.from(activatedCategory.parentNode.children);
  siblings.forEach((sibling) => {
    if (sibling !== activatedCategory) sibling.classList.remove('category-select');
  });
  ```

  <br>

### ✒ JavaScript로 직접 가상 요소의(`::after`) 스타일을 변경할 수 없다.

  <br>

### ✒ 전체 카테고리 데이터 json파일 생성

  ```js
  let img = document.querySelector('.MediaNewsView-module__news_logo___LwMpl > img');
  let imgLink = document.querySelector('.MediaNewsView-module__news_logo___LwMpl');
  let imgTime = document.querySelector('.MediaNewsView-module__time___fBQhP');
  let mainImgLink = document.querySelector('.MediaNewsView-module__desc_left___jU94v > a');
  let mainImg = document.querySelector('.ImgView-module__content_img___QA0gl > img');
  let headLines = [];
  let headLineTag = '.MediaNewsView-module__desc_item___OWjz3 > a';
  document.querySelectorAll(headLineTag).forEach((value) => {
    headLines.push({
      link: value.href,
      headline: value.textContent,
    });
  });
  ```

  ```js
  {"imgSrc":img.src, "imgName":img.alt, "imgLink":imgLink.href, "imgTime":imgTime.textContent, "mainImgLink":mainImgLink.href , "mainImgSrc":mainImg.src, "mainImgHeadLine":mainImg.alt, "headLines":headLines}
  ```

  브라우저에서 위의 코드를 사용하여 페이지 각각의 데이터를 얻어와서 json형식으로 만들어줬다.  
  `/src/json/categoryNewsData.json`

  <br>

### ✒ JavaScript에서 <b>거짓</b>으로 평가되는(falsy) 값

  - false
  - 0 (숫자 0)
  - -0 (음수 0)
  - 0n (BigInt의 0)
  - "", '', ```` (빈 문자열)
  - null
  - undefined
  - NaN (Not a Number)

    위 목록에 있는 값들 이외의 값들은 모두 참으로 평가되어,  
    (if 문에서) 해당 조건문이 참일 때 실행될 코드 블록을 실행하게 된다.  
    빈 문자열도 falsy값인 걸 잊고있었다!

  <br>

### ✒ 해체 할당(destructuring assignment)

  : 구조화된 배열이나 객체에서 속성이나 값을 쉽게 추출할 수 있게 하는 JavaScript의 표현식

  - 1. 객체 해체 할당

    ```js
    const person = { name: 'John', age: 30 };
    const { name, age } = person;

    console.log(name); // 출력: John
    console.log(age); // 출력: 30
    ```

  - 2. 배열 해체 할당

    ```js
    const colors = ['red', 'green', 'blue'];
    const [firstColor, secondColor] = colors;

    console.log(firstColor); // 출력: red
    console.log(secondColor); // 출력: green
    ```

    배열의 경우, 변수들은 배열 내의 값에 위치에 따라 할당된다.

  - 3. 함수에서의 해체 할당

    ```js
    function displayUser({ name, age }) {
      console.log(`Name: ${name}, Age: ${age}`);
    }

    const user = { name: 'Jane', age: 28 };

    displayUser(user);
    ```

    user 객체를 매개변수로 받아서 내부의 name과 age 속성을 직접 변수로 사용할 수 있다.

  - 4. 기본값 설정

    ```js
    const { name, age, gender = 'unknown' } = person;

    console.log(gender); // 만약 person 객체에 gender 속성이 없다면, 출력: unknown
    ```

    해체 할당을 할 때 변수에 기본값을 설정할 수도 있다.  
    해당 속성이 객체나 배열에 존재하지 않을 때 유용하다.

  <br>

### ✒ 클래스 값 대신 아이디 값  
   카테고리에 카테고리 인덱스 번호를 넣어 구분해주려고 번호를 붙여줬었다.  
   하지만, 그 값은 고유한 값이므로 id로 지정하는게 맞는 것 같아서 수정했다.

  <br>

### ✒ 정규 표현식
  그리고 카테고리를 클릭했을 때 해당하는 카테고리가 무엇인지 판별할 때는 정규 표현식을 이용해보았다.

  그리고 해당하는 카테고리의 번호를 알기 위해서는  
  `RegExp.prototype.exec()`메소드를 사용하여 매칭된 부분의 정보를 얻을 수 있었다.

  <br>

### ✒ `exec()` 메소드
    : 정규 표현식에 괄호를 사용해 그룹을 생성하고,  
    이 그룹은 매칭된 문자열 중에서 괄호로 묶인 부분을 추출하는 데 사용된다.

    exec() 메소드는 매칭이 성공하면 매칭 결과를 담은 배열을 반환하고,  
    첫 번째 요소(match[0])에는 전체 매칭 문자열이,  
    두 번째 요소(match[1])에는 첫 번째 괄호 그룹에 해당하는 문자열이 들어간다.

  `^category(\d+)$` 패턴에서 `(\d+)` 부분이 그룹을 형성하며, category 뒤에 오는 숫자들을 매칭함.

  ❗ 그리고 이걸 정수로 변환해줘야 했다!

  ```js
  const idPattern = /^category(\d+)$/;
  const match = idPattern.exec(e.target.id);
  if (match) {
    LIST_DATA.CURRENT_CATE_IDX = parseInt(match[1]); // 숫자로 변환하여 저장
    LIST_DATA.PAGE_IN_LIST = 1;
  }
  ```

  - `^` : 문자열의 시작
  - `\d+` : 하나 이상의 숫자가 이어져야 함을 의미
  - `$` : 문자열의 끝  

  <br>

### ✒ fetch()와 Promise  
구독할 데이터가 이미 존재하는 지 여부를 알기 위해서
먼저, `fetch()`를 실행하고 
그 다음, 그 데이터로 includes()로 존재 여부를 판단해야 했는데,

<b>Promise사용 중 return을 사용하지 않아서 비동기 처리가 제대로 되지 않았다.</b>  

정확히는 fetchSubscriptionsData 함수에서 내부 비동기 작업(fetch 호출 및 그 결과 처리)이 완료될 때까지 기다렸다가  
그 결과를 외부로 전달하지 않았기 때문에 발생한 문제였다.  

함수 내에서 비동기 작업을 수행하고 이를 await로 기다리더라도,  
해당 함수가 비동기 작업의 완료를 외부에 알리기 위해서는 작업의 완료를 나타내는 프로미스를 반환해야 한다. 

async 함수는 자동적으로 그 결과를 프로미스로 감싸서 반환하지만,  
async 함수 내에서 .then() 체인 또는 다른 프로미스 기반 작업을 사용할 경우, 해당 작업들의 완료를 명시적으로 처리하고 <b>결과를 반환하기 위해 return문을 사용해야 한다.</b>  

아래는 Promise를 사용했을 때의 코드이다.
 
```js
 return new Promise((resolve, reject) => {
    fetch('http://localhost:3000/subscriptions')
      .then((response) => response.json())
      .then((data) => {
        console.log(data);
        this.subscriptonsData = data;
        resolve(); // 데이터 로딩이 완료되면 resolve를 호출
      })
      .catch((error) => {
        console.error(error);
        reject(error); // 오류 발생 시 reject를 호출
      });
  });
```
근데 코드의 일관성과 가독성을 위해 async/await로 변경하였다.

이 때, response.json()에는 await를 붙여주지 않아서 에러가 발생했다.

```js
async function fetchData() {
  try {
    const response = await fetch('http://example.com/data');
    const data = await response.json(); // 비동기적으로 JSON 파싱을 기다림
    console.log(data); // 파싱된 데이터를 사용
  } catch (error) {
    console.error("Fetching data failed:", error);
  }
}
```

response.json()은 실제로 비동기적으로 작동한다.  
이 메서드는 응답 본문을 JSON으로 파싱하는 작업을 수행하는데, 이 과정이 비동기적으로 이루어지며,  
파싱된 결과를 포함하는 프로미스를 반환한다.

fetch API를 사용할 때, 네트워크 응답이 도착하면  
⬇    
fetch는 Response 객체를 포함하는 프로미스를 해결한다.  
⬇    
이 Response 객체는 여러 메서드를 제공하는데,  
그 중 json() 메서드는 응답 본문을 JSON으로 파싱하고,   
파싱된 객체를 반환하는 프로미스를 제공한다.  

```js
const response = await fetch('http://localhost:3000/subscriptions');
```
```js
🔽 console.log(response);
```  
![image](https://github.com/minjeongHEO/fe-newsstand/assets/96780693/b5790ebc-742d-481d-a216-26818fb5a761)

```js
🔽 console.log(response.json());
```  
![image](https://github.com/minjeongHEO/fe-newsstand/assets/96780693/ce5af149-2c13-4d51-a41f-84ab6c982f70)


