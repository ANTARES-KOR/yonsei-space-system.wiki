## 📌 설명
공간대관 시스템의 다양한 기능을 사용하는 API를 `electron` 을 이용하여 제공하고 있다.



## 📌 사용방법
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




## 📌 API Docs

### 📎 Login API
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

### 📎 건물 및 강의실 목록 조회 API

- 인터페이스
```typescript
function getBuildingRoomList() : Promise<BuildingInfo[]>
```

- Return
건물 및 해당 건물의 강의실 정보를 배열 형태로 반환
```typescript
type RoomInfo = {
	room_name: string;
	room_uid: number;
}

type BuildingInfo = {
	building_name: string;
	building_uid: number;
	rooms: RoomInfo[];
}
```

### 📎 강의실 대관현황 조회 API

- 인터페이스
	- `building_uid` : 대관하고자 하는 건물의 번호
	ex. `122`, `112`
	- `room_uid` : 강의실 번호 
	ex. `14151, 14152, 14158`
	
```typescript
	function getReservations(building_uid: number, room_uid: number): Promise<GroupedReservation[]>
```

- Return
대관 현황을 날짜별로 배열 단위로 묶어서 반환
```typescript
type GroupedReservation = {
	date: 'yyyy-MM-dd';
	reservations: {
		id: string;
		title: string; // 제목
		start: string; // 시작시간 "HH:mm"
		end: string; // 끝나는 시간 "HH:mm"
		date: 'yyyy-MM-dd';
		url: string; // 대관정보 url
		allDay: boolean; // 종일대관
	}[]
}[]
```
