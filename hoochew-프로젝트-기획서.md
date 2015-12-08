
#서비스 소개
저희집 고양이 후추는 모든 것을 알고 있습니다. 후추앞에서 진실을 감추기란 불가능합니다.
그의 앞에 우리는 모든 허물을 벗어던지고 자신의 참모습을 드러냅니다.
그녀와 함께 강변역 포장마차에서 떠먹던 오뎅국물,
자취방에서 홀로 우리들의 행복한 시간을 보며 흘린 눈물을 닦은 휴지,
네명이서 탕수육을 먹었는데 간장을 두 종지만 준 중국집 리뷰까지.
후추는, 말없이 모든 것을 받아들입니다.
부끄러워 스쳐간 그 아름다운 감정과 생각들을 그에게 말해보세요.
you are what you tell hoochew.


하이데거의 실존철학 중 현존재란 개념이 있다. 그 안에서도 3가지 주요 개념이 있는데 이중 내존재(In-sein)라는 개념이 있다.

>...현존재는 마치 컵 '안의' 물처럼 그렇게 단순히 세계 안에서 세계에 대해 공간적 관계를 맺으며 존재하지 않는다. 오히려 현존재는 세계 안에서 실존한다. 세계 안에서 정을 붙인 채 부대껴가며 몰입해 살아가는 것이 현존재의 현사실이다. 내-존재란 바로 이렇게 현존재가 세계 안에 몰입해 살고 있음을 의미한다...(후략)
> \- [네이버 지식백과] 내-존재 [內-存在, In-sein, Being-in] (하이데거 『존재와 시간』 (해제), 2004., 서울대학교 철학사상연구소)

이처럼 현존재인 인간에게 있어서 *무엇인가에 몰입해 살아가는 것*은 그를 결정짓는 매우 중요한 3가지 특징 중 하나인데, 인터넷 상에는 딱히 이를 나타낼 공간이 없다.... 뭔가 쓰다보면 길어질꺼같아서 급히 정리하면 이러한 하이데거의 내존재 철학을 기반으로 스스로 세계와 관계를 갖는 부분을 표현할 수 있는 사이트를 만들고자 한다.

# SW functions

간단한 회원가입 후 로그인 기능
다양하고 디테일한 순간의 감상들을 기록.

# Operation and Development Env.

##MEAN STACK
- Front : Javascript,angular NoSQL(mongo)
- back : Node, Express, Mongo
- operation Env. : Ubuntu 12.04.5 LTS

# Rough data model

var user = {
    email: String,
    password: String,
    name: String
};

var story = {
    title: String,
    content: String,
    author: String,
    date: { type: Date, default: Date.now }
});


var comment = {
    content: String,
    author: String,
    date: { type: Date, default: Date.now },
    commnent_id: Schema.Types.ObjectId
};
Schedule
기본적인 front 작업하기
서버, 디비 연결하기
게시판 글 올리기
회원가입 로그인 기능 만들기

