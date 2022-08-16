### 설명
공간대관 시스템의 다양한 기능을 사용하는 API를 `electron` 을 이용하여 제공하고 있다.

---

### 사용방법
`electron.js`  의 `contextBridge` API를 이용해서 필요한 함수들을 `window` 인터페이스에 등록시켜서 사용한다. 

현재 제공하고 있는 함수들은 `window.YonseiSpaceSystem` 에서 제공하고 있다.

**예시**
```tsx
<button type='button' onClick={() => {
	window.YonseiSpaceSystem.login(id, pw);	
}}>
	login
</button> 
```

> ✂️ 유의해야 할 점
> typescript를 사용하면서 바로 `window.YonseiSpaceSystem.login()` 을 호출하려면 typescript에서 에러를 낸다.
> 왜냐하면 window 객체에 `YonseiSpaceSystem` 이 등록되어 있다는 것을 타입스크립트가 모르기 때문!
> 따라서 관련 인터페이스를 직접 등록해 줘야 한다. [관련 링크](https://bobbyhadz.com/blog/typescript-extend-window)

---

### Login API
- 인터페이스
	```ts
	function login(id: string, pw: string) : Promise<boolean>
	```
- parameter
	- `id` : 학번
	- `pw` : 비밀번호
- return
	- `true` : 로그인 성공
	- `false` : 로그인 실패
	- Promise 형태로 전달한다.