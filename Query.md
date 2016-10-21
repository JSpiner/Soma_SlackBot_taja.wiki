#DASHBOARD_QUERY
<br></br>

####*00.오늘 앱 설치수*
~~~
select count(*) as todayInstall from TEAM WHERE DATE(TEAM.team_joined_time) = CURDATE() 
~~~
***

<br></br>

####*01.오늘 게임 플레이수 (game_start_time기준)*
~~~
select count(*) as todayPlay  from GAME_INFO as gi inner join GAME_RESULT as gr on gi.game_id = gr.game_id  WHERE DATE(gi.start_time) = CURDATE() 
~~~

***

<br></br>

####*02.비활성 유저 수 (game_end_time기준 7 일이상으로 접속 x)*

-- 1. 유저의  게임id에서 최신 datetime 을 보여준다.
~~~
select gr.user_id,gi.end_time from GAME_INFO as gi inner join GAME_RESULT as gr on gi.game_id = gr.game_id 
~~~
-- 2. 유저의 가장 최신 dateTime을 구했다.
~~~
select gr.user_id as userId,Max(gi.end_time) as recentTime from GAME_INFO as gi inner join GAME_RESULT as gr on gi.game_id = gr.game_id group by gr.user_id
~~~
-- 3. 유저의 최신 dateTime과 현재시간을 비교해 7일이 지났나 확인한다.

-- 4. Max(gi.end_time)<DATE_SUB(CURDATE(), INTERVAL 7 DAY)값이 
-- 	  true이면 7일이 지난경우 => inActive.
--    false이면 7일 안쪽인경우 => Active.
--  즉, Max(gi.end_time)<DATE_SUB(CURDATE(), INTERVAL 7 DAY) 값이  트루일경우를 모두 더해주면된다.
~~~
select gr.user_id as userId,Max(gi.end_time) as recentTime, Max(gi.end_time)<DATE_SUB(CURDATE() , INTERVAL 7 DAY) as isInActive from GAME_INFO as gi inner join GAME_RESULT as gr on gi.game_id = gr.game_id group by gr.user_id
~~~

***

<br></br>

####*03.비활성 팀 수 (game_end_time기준 7 일이상 게임정보가 x)* 
-- 아래쿼리에서 isInActive 벨류를 모두 더해주면 비활성화 팀 수 가 된다.
~~~
select team_id,gameTotal,inActiveGameTotal,gameTotal!=inActiveGameTotal as isActive
from(
select gi.team_id as team_id,(
    select count(*) from GAME_INFO where team_id in( 
        select team_id from GAME_INFO where team_id =gi.team_id
     )   
) AS gameTotal,count(*) as inActiveGameTotal
from GAME_INFO as gi where gi.end_time < DATE_SUB(CURDATE(), INTERVAL 7 DAY)   group by gi.team_id
) as sub  
~~~

***

<br></br>

####*04.유저수 / 오늘만 / 시간대별 플레이한사람*

~~~
select hour(gi.end_time) as hour ,count(*) as cnt from GAME_INFO as gi inner join GAME_RESULT as gr on gi.game_id = gr.game_id  where gi.end_time > curdate() group by hour(
~~~

***
<br></br>

####*05.유저수 / 오늘~ 최근 1달전까지 / 일별 플레이사람*

~~~
select day(gi.end_time) as day ,count(*) as cnt from GAME_INFO as gi inner join GAME_RESULT as gr on gi.game_id = gr.game_id  where gi.end_time > date_sub(now(),INTERVAL 1 month)  group by day(gi.end_time) 
~~~

***
<br></br>

####*06.유저수 / 오늘~  1년전까지 / 달별 플레이사람*

~~~
select month(gi.end_time) as month ,count(*) as cnt from GAME_INFO as gi inner join GAME_RESULT as gr on gi.game_id = gr.game_id  where gi.end_time > date_sub(now(),INTERVAL 1 year)  group by month(gi.end_time) 
~~~

***
<br></br>

####*07.팀 목록과 함께 팀당 평균점수, 최고점수, 최근이용시간, 총 유저수 등 불러오기*
~~~
SELECT *, 
( 
    SELECT count(user_id) 
    FROM USER 
    WHERE 
        USER.team_id = TEAM.team_id 
) as user_num, 
( 
    SELECT count(team_id) 
    FROM GAME_INFO 
    WHERE 
            GAME_INFO.team_id = TEAM.team_id 
) as game_num, 
( 
    SELECT AVG(score) 
    FROM GAME_RESULT 
    INNER JOIN USER 
    ON 
        USER.user_id = GAME_RESULT.user_id 
    WHERE 
        USER.team_id = TEAM.team_id 
) as avg_score, 
( 
    SELECT MAX(score) 
    FROM GAME_RESULT 
    INNER JOIN USER 
    ON 
        USER.user_id = GAME_RESULT.user_id 
    WHERE 
        USER.team_id = TEAM.team_id 
) as max_score, 
( 
    SELECT MAX(start_time) 
    FROM GAME_INFO 
    WHERE 
        GAME_INFO.team_id = TEAM.team_id 
) as recent_play_time 
from TEAM ;
~~~

***

<br></br>

####*08.팀수  /최근 오늘만 / 시간대별 플레이한 팀수*

~~~
select hour(gi.end_time)as hour ,count(*) as cnt from GAME_INFO as gi where gi.end_time > curdate() group by hour(gi.end_time)
~~~

***

<br></br>

####*09.팀수 /최근 한달간 / 일별 플레이한 팀수*

~~~
select day(gi.end_time)as day,count(*) as cnt from GAME_INFO as gi where gi.end_time > date_sub(now(),INTERVAL 1 month)  group by day(gi.end_time)
~~~

***

<br></br>

####*10.팀수  /최근 1년간 / 달별 플레이한 팀수*
~~~
select month(gi.end_time)as month,count(*) as cnt from GAME_INFO as gi where gi.end_time > date_sub(now(),INTERVAL 1 year)  group by month(gi.end_time)
~~~

***

<br></br>

####*11. [batch] datilyWorker  /최신플레이 타임이 최근 1주간 인사람 => active유저
~~~
select * from (select MAX(gi.end_time) as recentTime,u.user_id from USER as u inner join GAME_RESULT as gr on u.user_id = gr.user_id inner join GAME_INFO as gi on gi.game_id = gr.game_id group by u.user_id) as rt where rt.recentTime > DATE_SUB(CURDATE() , INTERVAL 7 DAY)
~~~

***

<br></br>

####*12. [batch] datilyWorker  /최신플레이 타임이 최근 1주가 넘은사람 => inActive유저
~~~
select * from (select MAX(gi.end_time) as recentTime,u.user_id from USER as u inner join GAME_RESULT as gr on u.user_id = gr.user_id inner join GAME_INFO as gi on gi.game_id = gr.game_id group by u.user_id) as rt where rt.recentTime < DATE_SUB(CURDATE() , INTERVAL 7 DAY)
~~~

***

<br></br>

####13. [RANK] USER Score평균으로 랭킹된 정보를 출력한다.

-- user랭크 먹이기
-- 100명중에  내가 랭크가 3위이면 3% 이다. 를 생각한다.
-- 유저 랭크 먹이는 방법.모든 유저의 점수의 평균으로  랭크를먹인다.
-- #celery 에서 게임이 끝나 게임result 가 인설트 되면
-- 아래로직을통해 등수를 산출하고 => 산출된 등수를 비교해서 업데이트 해준다.

~~~

select * ,
(
	SELECT count(*)
	FROM ( 
		select user_id,avg(score) as scoreAvgUser from GAME_RESULT group by user_id  order by scoreAvgUser desc
	)
	userScoreTB
) as userAllCnt
from (
	SELECT @counter:=@counter+1 as rank ,userScoreTB.user_id,userScoreTB.scoreAvgUser as average
	FROM ( 
		select user_id,avg(score) as scoreAvgUser from GAME_RESULT group by user_id  order by scoreAvgUser desc
	)
	userScoreTB
	INNER JOIN (SELECT @counter:=0) b 
) as rankTB where user_id ="%s"

~~~
//level,user_id,average,userAllCnt 를 리턴한다.

**매번게임이 끝난후 level/userAllcnt로 %를 계산하여 level를 정하고 정해진 rankf를 해당 user_level을 업데이트 하여야한다.**

***
<br></br>

####14.[RANK] 채널에 최근 10개의 게임데이터를 가져와 한번이라도 플레이한 유저의 랭크를 출력한다.

-- 해당 채널의 10개의 최근게임 의  game_result를 취합해 랭크를 먹인다.

-- 10개의 최근게임에 해당하는 game_id의  game_result의 집합. 
-- 여기서 각 유저별로 group by 로 취합해서  userLevel을 가져오고  해당 user의 level의 평균으로 channel의 랭크를 준다.

~~~
select u.user_id,u.user_level from (	
	select  * from GAME_INFO as gi where channel_id = '%s'  order by gi.start_time desc LIMIT 10
) as recentGameTB 
inner join GAME_RESULT as gr on recentGameTB.game_id = gr.game_id
inner join USER as u on u.user_id = gr.user_id group by u.user_id
~~~

//user_id,user_level을 리턴한다.
**매번게임이 끝난후 위 결과의 user_level의 평균을 구해 채널 level을 업데이트한다.**

***
<br></br>

####15.[batch] user_daily_active insert 함수.
-- 사전조건
-- 팀이 최초 생성되면 USER_DAILY_ACTIVE에 디폴트로 추가해줘야도니다.
-- 최근 1주일 플레이한 유저중 user_daily_active 값이 바뀐유저가 있다면 user_daily_active 테이블에 값을 추가해준다.

~~~

select  *from(

-- 최근 1주일 내로 플레이한 유저들
select * , 1 as isActive from (select MAX(gi.end_time) as recentTime,u.user_id from USER as u inner join GAME_RESULT as gr on u.user_id = gr.user_id inner join GAME_INFO as gi on gi.game_id = gr.game_id group by u.user_id) as rt where rt.recentTime > DATE_SUB(CURDATE() , INTERVAL 7 DAY)

)as inActiveUsers inner join (

-- User Daily Active에 가장 최근 데이터를 유저별로가져온다.
select ud.date,ud.user_id,ud.active from(
select MAX(ud.date) as currentDate,ud.user_id  from USER_DAILY_ACTIVE as ud group by ud.user_id
) as tt inner join USER_DAILY_ACTIVE as ud on tt.currentDate =ud.date

-- 최근 1주일 내로 플레이한 유저중 > user daily active에 가장 최근인 데이터들과 active여부를  비교하였을떄.
-- 두 active의 값이 같다면 ==> 수정해줄필요없음 . 이미 활성유저이고 오늘체크도 활성유저임으로.
-- 두active의 값이 다르다면 => 수정해야함. 1주일내 플레이어는 무조건 1이고,daily active 최근데이터가 0 이면 =>1로 아니면 그대로
) as ud  on inActiveUsers.user_id = ud.user_id where inActiveUsers.isActive != ud.active


~~~
-- 최근 1주일넘어 플레이한 유저중 user_daily_active 값이 바뀐유저가 있다면 user_daily_active 테이블에 값을 추가해준다.

~~~
select  inActiveUsers.user_id,inActiveUsers.isActive as curActive,ud.active as preActive from(

-- 최근 1주일 넘은사람.
select  * , 0 as isActive from (select MAX(gi.end_time) as recentTime,u.user_id from USER as u inner join GAME_RESULT as gr on u.user_id = gr.user_id inner join GAME_INFO as gi on gi.game_id = gr.game_id group by u.user_id) as rt where rt.recentTime < DATE_SUB(CURDATE() , INTERVAL 7 DAY)

)as inActiveUsers inner join (

-- User Daily Active에 가장 최근 데이터를 유저별로가져온다.
select ud.date,ud.user_id,ud.active from(
select MAX(ud.date) as currentDate,ud.user_id  from USER_DAILY_ACTIVE as ud group by ud.user_id
) as tt inner join USER_DAILY_ACTIVE as ud on tt.currentDate =ud.date

-- 최근 1주일 내로 플레이한 유저중 > user daily active에 가장 최근인 데이터들과 active여부를  비교하였을떄.
-- 두 active의 값이 같다면 ==> 수정해줄필요없음 . 이미 비활성유저 오늘체크도 비활성
-- 두active의 값이 다르다면 => 수정해야함.
) as ud  on inActiveUsers.user_id = ud.user_id where inActiveUsers.isActive != ud.active

~~~
** 위와같이 바뀐유저들을 테이블에 추가하는 이유는 후에 어느시점에 해당유저의 활성화가 바뀌었나 확인하는 로그성 기록과, admin페이지에서 월/달 별로 그래프를 쉽게 보기위해서이다**


***
<br></br>

####16.[batch]team_daily_active insert 함수.
-- 사전조건
-- 팀이 최초 생성되면 TEAM_DAILY_ACTIVE에 디폴트로 추가해줘야도니다.

-- 01 기존 에 같은 값들이 저장되어잇어야된다.
-- 02 과거값과 기존값이 바꿀경우만 추가해준다.
-- 03 과거의 값과 달라졌다 면 0-> 1 or 1->0(활성이면 비활성, 비활성이면 활성)
-- 04 이테이블이 존재할경우 해당 테이블 을 Team_Daily_active에 추가해주면된다.

~~~
	select sub.team_id,sub.gameTotal!=sub.inActiveGameTotal as curActive,td.date,td.active as preActive
		from( 
		select gi.team_id as team_id,( 
    	select count(*) from GAME_INFO where team_id in( 
        select team_id from GAME_INFO where team_id =gi.team_id 
     	)   
		) AS gameTotal,count(*) as inActiveGameTotal 
		from GAME_INFO as gi where gi.end_time < DATE_SUB(CURDATE(), INTERVAL 7 DAY)   group by gi.team_id 
		) as sub inner join (
		
		select ta.date,ta.team_id,ta.active from(
		select MAX(ta.date) as currentDate,ta.team_id  from TEAM_DAILY_ACTIVE as ta group by ta.team_id
		) as tt inner join TEAM_DAILY_ACTIVE as ta on tt.currentDate =ta.date

		) as td  on td.team_id = sub.team_id where sub.gameTotal!=sub.inActiveGameTotal != td.active
~~~