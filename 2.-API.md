# api 목록

### HTTP api

- [x]  로비 정보 요청
    - 자세히
        - url: /api/game/lobby
        - get
        - request: none
        - response: LobbyDto[]
            
            ```
            title: string;
            interruptMode: boolean;
            privateMode: boolean;
            cur: number;
            ```
            
- [x]  자기 프로필 정보 요청
    - 자세히
        - url: /api/auth/userinfo
        - get
        - request: none
        - response: UserDto
            
            ```
            {
            userId: number;
            userName: string;
            profile: string;
            introduce: string;
            normalWin: number;
            normalLose: number;
            rankWin: number;
            rankLose: number;
            }
            ```
            
- [x]  다른 플레이어 프로필 정보 요청
    - 자세히
        - url: /api/auth/userinfo/:intra_id
        - get
        - request: none
        - response: UserDto
            
            ```
            {
            userId: number;
            userName: string;
            profile: string;
            introduce: string;
            normalWin: number;
            normalLose: number;
            rankWin: number;
            rankLose: number;
            }
            ```
            
- [x]  게임 기록 리스트
    - 자세히
        - url: /api/game/history?page=1
        - get
        - request: { page }
            
            ```jsx
            page: number; // 히스토리 페이지
            ```
            
        - response: HistoryDto
            
            ```jsx
            // HistoryDto
            {
            records: RecordDto[]; // 경기 기록 배열
            total: number; // 총 경기 기록 수
            }
            
            // RecordDto
            {
            id: number;
            gameType: number; // rank=0, normal=1
            winner: string; // winner intra id
            loser: string; // loser intra id
            time: Date; // record가 저장된 시간(경기 끝난 시점)
            }
            ```
            
            - page를 query로 넣어서 get 요청을 넣으면 전체 데이터 중 해당 페이지의 데이터를 size만큼 보낸다. (size = 10)
            - 전체 페이지 수는 total에서 size를 나누면 된다.
            - player1, player2와 winner, loser를 구분하는게 의미가 없어서 그냥 winner, loser만 보냄
- [x]  게임 기록 자세한 정보
    - 자세히
        - url: api/game/history/:id
        - get
        - request: id (path variable)
        - response: { record, winner, loser }
            
            ```jsx
            {
            record: RecordDto;
            winner: UserDto;
            loser: UserDto;
            }
            
            // RecordDto
            {
            id: number;
            gameType: number; // rank=0, normal=1
            winner: string; // winner intra id
            loser: string; // loser intra id
            time: Date; // record가 저장된 시간(경기 끝난 시점)
            }
            
            // UserDto
            {
            userId: number;
            userName: string;
            profile: string;
            introduce: string;
            normalWin: number;
            normalLose: number;
            rankWin: number;
            rankLose: number;
            }
            ```
            
- [x]  UserDto introduce 업데이트 해주는 api
    - 자세히
        - url : api/auth/user/introduce
        - post
        - request:
            
            ```jsx
            {
            introduce: string;
            }
            ```
            
        - response:
            
            ```jsx
            {
            userId: number;
            userName: string;
            profile: string;
            introduce: string;
            normalWin: number;
            normalLose: number;
            rankWin: number;
            rankLose: number;
            }
            ```
            

### 소켓 api

- [x]  user 접속 여부 확인
    - 자세히
        - message format: check-connection
        - payload:
            
            ```jsx
            userName: string;
            ```
            
        - response event:
            
            ```jsx
            'check-connection'
            {
            userName: string;
            isConnect: boolean;
            }
            ```
            
- [x]  메세지 보내기(게임 / 채팅방 공통)
    - 자세히
        - message format: message
        - payload:
            
            ```jsx
            {
            roomName: string;
            userName: string;
            message: string;
            }
            ```
            
- [x]  유저 이름 변경
    - 자세히
        - message format: user-name
        - payload:
            
            ```jsx
            userName: string;
            ```
            
        - response event:
            
            ```jsx
            성공 시: 'user-name'
            - 접속 중 전체 인원에게
            {
            before: string; // 변경 전 이름
            after: string; // 변경 후 이름
            }
            
            실패 시: 'user-fail'
            - 자기자신만
            {
            message: string;
            }
            ```
            
- [x]  유저 프로필 변경
    - 자세히
        - message format: user-profile
        - payload:
            
            ```jsx
            image: Express.Multer.File;
            ```
            
        - response event:
            
            ```jsx
            성공 시: 'user-profile'
            - 접속 중 전체 인원에게
            {
            userInfo: UserDto;
            imagePath: string;
            }
            
            실패 시: 'user-fail'
            - 자기자신만
            {
            message: string;
            }
            ```
            
- [x]  게임 리스트
    - 자세히
        - message format: game-list
        - payload: none
        - response event:
            
            ```jsx
            성공 시: 'game-list'
            games: LobbyDto[];
            
            // LobbyDto
            {
            title: game.title,
            interruptMode: game.interrupt_mode,
            privateMode: game.private_mode,
            cur: game.count,
            }
            ```
            
- [x]  게임 만들기
    - 자세히
        - message format: create-game
        - payload:
            
            ```jsx
            {
            roomName: string;
            gameDto: GameDto;
            }
            
            // GameDto
            {
            title: string;
            interrupt_mode: boolean;
            private_mode: boolean;
            password: string;
            }
            ```
            
        - response event:
            
            ```jsx
            성공 시: 
            - 자기자신: 'create-game'
            {
            gameDto: GameDto;
            ownerDto: UserDto;
            opponentDto: null;
            watchersDto: [];
            }
            - 자기 제외 나머지: 'new-game'
            gameDto: GameDto;
            
            실패 시: 'game-fail'
            message: string;
            
            // GameDto
            {
            title: string;
            interrupt_mode: boolean;
            private_mode: boolean;
            password: string;
            }
            // UserDto
            {
            userId: number;
            userName: string;
            profile: string;
            introduce: string;
            normalWin: number;
            normalLose: number;
            rankWin: number;
            rankLose: number;
            }
            ```
            
- [x]  게임 참가
    - 자세히
        - message format: join-game
        - payload:
            
            ```jsx
            {
            roomName: string;
            password: string;
            }
            ```
            
        - response event:
            
            ```jsx
            성공 시: 
            - 자기자신: 'join-game'
            {
            gameDto: GameDto;
            ownerDto: UserDto;
            opponentDto: UserDto;
            watchersDto: UserDto[];
            }
            - 참여 방 인원들: 'user-join-game'
            {
            message: string; // **가 들어왔습니다
            userInfo: userDto;
            type: number; // player=2
            }
            
            실패 시: 'game-fail'
            message: string;
            
            // GameDto
            {
            title: string;
            interrupt_mode: boolean;
            private_mode: boolean;
            password: string;
            }
            // UserDto
            {
            userId: number;
            userName: string;
            profile: string;
            introduce: string;
            normalWin: number;
            normalLose: number;
            rankWin: number;
            rankLose: number;
            }
            ```
            
- [x]  게임 관전
    - 자세히
        - message format: watch-game
        - payload:
            
            ```jsx
            {
            roomName: string;
            password: string;
            }
            ```
            
        - response event:
            
            ```jsx
            성공 시: 
            - 자기자신: 'watch-game'
            {
            gameDto: GameDto;
            ownerDto: UserDto;
            opponentDto: UserDto;
            watchersDto: UserDto[];
            }
            - 참여 방 인원들: 'user-watch-game'
            {
            message: string; // **가 들어왔습니다
            userInfo: userDto;
            type: number; // watcher=3
            }
            
            실패 시: 'game-fail'
            message: string;
            
            // GameDto
            {
            title: string;
            interrupt_mode: boolean;
            private_mode: boolean;
            password: string;
            }
            // UserDto
            {
            userId: number;
            userName: string;
            profile: string;
            introduce: string;
            normalWin: number;
            normalLose: number;
            rankWin: number;
            rankLose: number;
            }
            ```
            
- [x]  게임 나가기
    - 자세히
        - message format: leave-game
        - payload:
            
            ```jsx
            roomName: string;
            ```
            
        - response event:
            
            ```jsx
            성공 시: 
            - 자기자신: 'leave-game'
            message: string; // **에서 나왔습니다.
            - 모든 인원들: 'user-leave-game'
            {
            message: string; // **가 나갔습니다
            userInfo: userDto;
            type: number; // owner=1, player=2, watcher=3
            }set
            
            실패 시: 'game-fail'
            message: string;
            
            // UserDto
            {
            userId: number;
            userName: string;
            profile: string;
            introduce: string;
            normalWin: number;
            normalLose: number;
            rankWin: number;
            rankLose: number;
            }
            ```
            
- [x]  랭크 게임 대기 요청
    - 자세히
        - message format: match-rank
        - payload: none
        - response event:
            
            ```jsx
            매칭 대기: 응답 없음 
            
            매칭 성공 시: 'match-rank'
            {
            roomName: string;
            ownerDto: UserDto; // owner=먼저 매칭 누른 사람
            opponentDto: UserDto;
            }
            
            // UserDto
            {
            userId: number;
            userName: string;
            profile: string;
            introduce: string;
            normalWin: number;
            normalLose: number;
            rankWin: number;
            rankLose: number;
            }
            ```
            
- [x]  랭크 게임 대기 취소
    - 자세히
        - message format: cancel-rank
        - payload: none
        - response event: none
- [x]  게임 결과 저장
    - 자세히
        - message format: game-result
        - payload:
            
            ```jsx
            {
            winner: string;
            loser: string;
            type: number; // normal=0, rank=1
            }
            ```
            
        - response event:
            
            ```jsx
            성공 시: 'game-result'
            - 플레이어 두 명에게만
            {
            	winner : string;
            	loser : string;
            	type : number;
            }
            
            실패 시: 'game-fail'
            message: string
            ```
            
- [x]  DM 보내기
    - 자세히
        - message format: send-dm
        - payload
            
            ```jsx
            userName: string;
            ```
            
        - response event:
            
            ```jsx
            성공 시: 'friend-list'
            {
            title: string; // 방 제목
            userName: string; // 상대방 아이디
            }
            
            실패 시: 'friend-fail'
            message: string
            ```
            
- [x]  친구 목록
    - 자세히
        - api : ‘friend-list’
        - payload : none
        - response event:
            
            ```jsx
            성공 시: 'friend-list'
            friends: FriendDto[]
            // FriendDto
            {
            userName: string;
            profile: string;
            time: Date;
            status: number; // 'OFFLINE'=0, 'ONLINE'=1, 'PLAYING'=2
            }
            
            실패 시: 'friend-fail'
            message: string
            ```
            
- [x]  친구 요청 송/수신 목록
    - 자세히
        - api: ‘friend-request-list’
        - payload: none
        - response event:
            
            ```jsx
            성공 시: 'friend-request-list'
            requests: FriendDto[]
            // FriendDto
            {
            intra_id: string;
            profile: string;
            time: Date;
            type: number; // send=0, receive=1
            }
            
            실패 시: 'friend-fail'
            message: string
            ```
            
- [x]  친구 요청 신청
    - 자세히
        - api : ‘request-friend’
        - payload :
            
            ```jsx
            friendName: string;
            ```
            
        - response event:
            
            ```jsx
            성공 시:
            	-> 자기자신('request-friend')
            	-> 받는사람('new-friend')
            	{
            	userName: string;
            	profile: string;
            	}
            
            실패 시: 'friend-fail'
            message: string
            ```
            
- [x]  친구 요청 수락/거절
    - 자세히
        - api : ‘response-friend’
        - payload
            
            ```jsx
            {
            friendName : string
            type: boolean;
            }
            ```
            
        - response event:
            
            ```jsx
            성공 시:
            	-> 자기자신('response-friend')
            	-> 받는사람('friend-result')
            	{
            	userName: string;
            	profile: string;
            	type: boolean;
            	}
            실패 시: 'friend-fail'
            message: string
            ```
            
- [x]  친구 요청 삭제
    - 자세히
        - api : ‘cancel-friend’
        - payload
            
            ```jsx
            friendName : string
            ```
            
        - response event:
            
            ```jsx
            성공 시: 'cancel-friend'
            -> 자기자신 + 받는사람
            {
            userName: string;
            }
            
            실패 시: 'friend-fail'
            message: string
            ```
            
- [x]  친구 삭제
    - 자세히
        - api : ‘delete-friend’
        - payload
            
            ```jsx
            friendName : string
            ```
            
        - response event:
            
            ```jsx
            성공 시: 'delete-friend'
            -> 자기자신 + 받는사람
            {
            userName: string;
            }
            
            실패 시: 'friend-fail'
            message: string
            ```
            
- [x]  채팅방 만들기
    - 자세히
        - message format: create-chat
        - payload:
            
            ```jsx
            // [public, private, password] 
            // private 초대로만 입장 가능
            // password 비밀번호를 알아야 입장 가능
            roomName: string;
            type : number;
            password : string;
            ```
            
        - response event:
            
            ```jsx
            성공 시: 'chat-success'
            실패 시: 'chat-fail'
            
            // data
            {
            roomName: string;
            type: number; // public=0, private=1, password=2
            operator: string; // 방장 intra_id
            }
            ```
            
- [x]  채팅방 참가
    - 자세히
        - message format: join-chat
        - payload
            
            ```jsx
            {
            roomName: string;
            password: string;
            }
            ```
            
        - response event:
            
            ```jsx
            성공 시:
            - 자기자신
            	'join-chat-success'
            	{
            	roomName: string;
            	type: number; // public=0, private=1, password=2
            	operator: string; // 방장 intra_id
            	users: string[] // 방 내 유저들 intra_id
            	}
            - 자기 제외 방 내 모든 유저
            	'join-chat'
            	{
            	message: string;
            	roomName: string;
            	userName: string; //join user name
            	}
            
            실패 시: 'chat-fail'
            message: string;
            ```
            
- [x]  채팅방 나가기
    - 자세히
        - message format: leave-chat
        - payload
            
            ```jsx
            roomName: string;
            ```
            
        - response event:
            
            ```jsx
            성공 시: 'leave-chat'
            - 자기자신
            	'leave-chat-success'
            	roomName: string;
            - 자기 제외 방 내 모든 유저
            	'leave-chat'
            	{
            	message: string;
            	roomName: string;
            	userName: string; //leave user name
            	}
            
            실패 시: 'chat-fail'
            message: string;
            ```
            
- [x]  전체 채팅방 리스트 요청
    - 자세히
        - message format: all-chat
        - payload: none
        - response event:
            
            ```jsx
            'all-chat'
            chats: ChatDto[];
            
            // ChatDto
            {
            title: staring;
            type: number; // public=0, priavte=1, password=2
            operator: string;
            count: number;
            }
            ```
            
- [x]  유저가 참여 중인 채팅방 리스트 요청
    - 자세히
        - message format: chat-list
        - payload: none
        - response:
            
            ```jsx
            'chat-list'
            chats: ChatDto[];
            
            // ChatDto
            {
            title: staring;
            type: number; // public=0, priavte=1, password=2
            operator: string;
            count: number;
            }
            ```
            
- [x]  채팅방에 참여 중인 인원 리스트 요청
    - 자세히
        - message format: user-list
        - payload:
            
            ```jsx
            roomName: string;
            ```
            
        - response event:
            
            ```jsx
            'user-list'
            users: UserDto[];
            
            // UserDto
            {
            userId: number;
            userName: string;
            profile: string;
            introduce: string;
            normalWin: number;
            normalLose: number;
            rankWin: number;
            rankLose: number;
            }
            ```
            
- [x]  채팅방 강퇴
    - 자세히
        - api : ‘kick-user’
        - payload:
            
            ```jsx
            {
            	roomName : string,
            	userName : string,
            }
            ```
            
        - response event:
            
            ```jsx
            성공 시: 'kick-user'
            {
            userName: string; //leave user name
            roomName: string,
            }
            
            실패 시: 'chat-fail'
            message: string;
            ```
            
        - 방 전체 인원들에게 ‘chat-kick’ 이벤트 emit (요청한 사람 포함)
- [x]  Mute
    - 자세히
        - api : ‘mute-user’
        - payload:
            
            ```jsx
            {
            	roomName : string,
            	userName : string,
            }
            ```
            
        - response event:
            
            ```jsx
            성공 시:
            	-> 자기자신('mute-user')
            	{
            	userName: string;
            	roomName: string;
            	}
            	-> 받는사람('chat-muted')
            	roomName: string;
            	
            실패 시: 'chat-fail'
            message: string;
            ```
            
        - 방 전체 인원들에게 ‘chat-kick’ 이벤트 emit (요청한 사람 포함)
- [x]  채팅 비밀번호 변경
    - 자세히
        - message format: chat-password
        - payload:
            
            ```jsx
            {
            roomName: string;
            password: string;
            }
            ```
            
        - response event:
            
            ```jsx
            성공 시: 'chat-password'
            실패 시: 'chat-fail'
            message: string;
            ```
            
- [x]  채팅방 방장 변경
    - 자세히
        - message format: chat-operator
        - payload:
            
            ```jsx
            {
            roomName: string;
            operator: string; // next operator intra id
            }
            ```
            
        - response event:
            
            ```jsx
            성공 시: 'chat-operator'
            {
            roomName: string;
            operator: string;
            }
            
            실패 시: 'chat-fail'
            message: string;
            ```
            
- [x]  채팅방 유저 밴
    - 자세히
        - message format: ban-user
        - payload
            
            ```jsx
            {
            roomName: string;
            userName: string; // ban user intra id
            }
            ```
            
        - response event:
            
            ```jsx
            성공 시: 'ban-user'
            {
            userName: string; //leave user name
            roomName: string,
            }
            
            실패 시: 'chat-fail'
            message: string;
            ```
            
- [x]  채팅방 유저 밴 해제
    - 자세히
        - message format: ban-cancel
        - payload:
            
            ```jsx
            {
            roomName: string;
            userName: string; // user intra id to cancel ban
            }
            ```
            
        - response: banList
            
            ```jsx
            성공 시: 'ban-cancel'
            {
            roomName: string;
            userName: string;
            }
            
            실패 시: 'chat-fail'
            message: string;
            ```
            
- [x]  채팅방 밴 리스트 요청
    - 자세히
        - message format: ban-list
        - payload:
            
            ```jsx
            roomName: string;
            ```
            
        - response event:
            
            ```jsx
            성공 시: 'ban-list'
            {
            users: string[];
            }
            
            실패 시: 'chat-fail'
            message: string;
            ```
            
- [x]  차단 유저 리스트 요청
    - 자세히
        - message format: block-list
        - payload:
            
            ```jsx
            userName: string; // user intra id to cancel block
            ```
            
        - response event:
            
            ```jsx
            성공 시: 'block-list'
            blockUsers: string[]; // array of block user intra id
            
            실패 시: 'chat-fail'
            message: string;
            ```
            
- [x]  유저 차단
    - 자세히
        - message format: block-user
        - payload:
            
            ```jsx
            userName: string; // user intra id to cancel block
            ```
            
        - response event:
            
            ```jsx
            성공 시: 'block-user'
            userName: string;
            
            실패 시: 'chat-fail'
            message: string;
            ```
            
- [x]  유저 차단 해제
    - 자세히
        - message format: block-cancel
        - payload:
            
            ```jsx
            userName: string; // user intra id to cancel block
            ```
            
        - response event:
            
            ```jsx
            성공 시: 'block-cancel'
            userName: string;
            
            실패 시: 'chat-fail'
            message: string;
            ```
            
- [x]  친구 접속 확인
    - 자세히
        - event: connect-user
            
            ```jsx
            'connect-user'
            {
            userName: string;
            message: string; // '${intra_id}가 접속했습니다'
            }
            ```
            
- [x]  친구 게임 시작
    - 자세히
        - event: user-ingame
            
            ```jsx
            'user-ingame'
            {
            userName: string;
            message: string; // '${intra_id}가 게임 중입니다'
            }
            ```
            
- [x]  친구 게임 종료
    - 자세히
        - event: user-leave-game
            
            ```jsx
            'user-leave-game'
            {
            username: string;
            message: string; // '${intra_id}의 게임이 끝났습니다'
            }
            ```
            
- [x]  친구 앱 종료
    - 자세히
        - event: disconnect-user
            
            ```jsx
            'disconnect-user'
            {
            username: string;
            message: string; // '${intra_id}가 접속을 해제했습니다.'
            }
            ```
            
- [x]  일반 게임 초대
    - 자세히
        - api: game-invite
        - payload
            
            ```jsx
            {
            	roomName: string;
            	userName : string;g
            }
            ```
            
        - respose event:
            
            ```jsx
            성공 시: 'game-invite'
            - 자기자신 + 받는사람
            {
            roomName : string,
            userName: string, // 초대한 사람-받는 사람 서로 상대방꺼
            }
            
            실패 시: 'game-fail'
            {
            message: string;
            }
            ```
            
- [x]  일반 게임 초대 수락
    - 자세히
        - api: game-accept
        - payload
            
            ```jsx
            {
            	roomName :string;
            }
            ```
            
        - respose event:
            
            ```jsx
            성공 시: 
            - 자기자신: 'join-game'
            {
            gameDto: GameDto;
            ownerDto: UserDto;
            opponentDto: UserDto;
            watchersDto: UserDto[];
            }
            - 참여 방 인원들: 'user-join-game'
            {
            message: string; // **가 들어왔습니다
            userInfo: userDto;
            type: number; // player=2
            }
            
            실패 시: 'game-fail'
            message: string;
            
            // GameDto
            {
            title: string;
            interrupt_mode: boolean;
            private_mode: boolean;
            password: string;
            }
            // UserDto
            {
            userId: number;
            userName: string;
            profile: string;
            introduce: string;
            normalWin: number;
            normalLose: number;
            rankWin: number;
            rankLose: number;
            }
            ```
            
- [x]  일반 게임 초대 거절
    - 자세히
        - api: game-reject
        - payload
            
            ```jsx
            {
            	userName: string; // 초대한 사람 이름
            	roomName :string;
            }
            ```
            
        - respose event:
            
            ```jsx
            성공 시: 'game-reject'
            - 자기자신 + 초대한 사람
            {
            	roomName: string;
            	userName: string;
            }
            
            실패 시: 'game-fail'
            message: string;
            ```
            
- [x]  일반 게임 초대 취소
    - 자세히
        - api: game-cancel-invite
        - payload
            
            ```jsx
            {
            	roomName :string;
            	userName: string;
            }
            ```
            
        - respose event:
            
            ```jsx
            성공 시: 
            - 자기자신 + 초대한 사람: 'game-cancel-invite'
            {
            	userName: string;
            	roomName: string;
            }
            
            실패 시: 'game-fail'
            message: string;
            ```
            
- [x]  채팅방 초대
    - 자세히
        - api: chat-invite
        - payload
            
            ```jsx
            {
            	roomName :string;
            	userName: string;
            }
            ```
            
        - respose event:
            
            ```jsx
            성공 시: 
            - 자기자신 + 초대한 사람: 'chat-invite'
            {
            	userName: string;
            	roomName: string;
            }
            
            실패 시: 'chat-fail'
            message: string;
            ```
            
- [x]  채팅방 초대 수락
    - 자세히
        - api: chat-accept
        - payload
            
            ```jsx
            
            	roomName :string;
            
            ```
            
        - respose event:
            
            ```jsx
            성공 시:
            - 자기자신
            	'join-chat-success'
            	{
            	roomName: string;
            	type: number; // public=0, private=1, password=2
            	operator: string; // 방장 intra_id
            	users: string[] // 방 내 유저들 intra_id
            	}
            - 자기 제외 방 내 모든 유저
            	'join-chat'
            	{
            	message: string;
            	roomName: string;
            	userName: string; //join user name
            	}
            
            실패 시: 'chat-fail'
            message: string;
            ```
            
- [x]  채팅방 초대 거절
    - 자세히
        - api: chat-reject
        - payload
            
            ```jsx
            {
            	roomName :string;
            	userName: string;
            }
            ```
            
        - respose event:
            
            ```jsx
            성공 시: 
            - 자기자신 + 초대한 사람: 'chat-reject'
            {
            	userName: string; // 상대방 userName
            	roomName: string;
            }
            
            실패 시: 'chat-fail'
            message: string;
            ```
            
- [x]  채팅방 초대 취소
    - 자세히
        - api: chat-cancel-invite
        - payload
            
            ```jsx
            {
            	roomName :string;
            	userName: string;
            }
            ```
            
        - respose event:
            
            ```jsx
            성공 시: 
            - 자기자신 + 초대한 사람: 'chat-cancel-invite'
            {
            	userName: string; // 상대방 userName
            	roomName: string;
            }
            
            실패 시: 'chat-fail'
            message: string;
            ```
