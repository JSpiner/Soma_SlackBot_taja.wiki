#DASHBOARD_QUERY

####*00.오늘 앱 설치수*
~~~
select count(*) as todayInstall from TEAM WHERE DATE(TEAM.team_joined_time) = CURDATE() 
~~~

***


####*01.오늘 게임 플레이수 (game_start_time기준)*
~~~
select count(*) as todayPlay  from GAME_INFO as gi inner join GAME_RESULT as gr on gi.game_id = gr.game_id  WHERE DATE(gi.start_time) = CURDATE() 
~~~

***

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


####*03.비활성 팀 수 (game_end_time기준 7 일이상 게임정보가 x)* 
-- 아래쿼리에서 isInActive 벨류를 모두 더해주면 비활성화 팀 수 가 된다.
~~~
select team_id,gameTotal,inActiveGameTotal,gameTotal=inActiveGameTotal as isInActive

from(
select gi.team_id as team_id,(
-- 	여기서 전체 사이즈보여줘야됨. 원본은 값을보여주고
	select count(*) from GAME_INFO where team_id in( 
		select team_id from GAME_INFO where team_id =gi.team_id
	 )	 
) AS gameTotal,count(*) as inActiveGameTotal
from GAME_INFO as gi where gi.end_time < DATE_SUB(CURDATE(), INTERVAL 7 DAY)   group by gi.team_id
) as sub
~~~

***


####*04.유저수 / 오늘만 / 시간대별 플레이한사람*

~~~
select hour(gi.end_time) as hour ,count(*) as cnt from GAME_INFO as gi inner join GAME_RESULT as gr on gi.game_id = gr.game_id  where gi.end_time > curdate() group by hour(
~~~

***

####*05.유저수 / 오늘~ 최근 1달전까지 / 일별 플레이사람*

~~~
select day(gi.end_time) as day ,count(*) as cnt from GAME_INFO as gi inner join GAME_RESULT as gr on gi.game_id = gr.game_id  where gi.end_time > date_sub(now(),INTERVAL 1 month)  group by day(gi.end_time) 
~~~

***

####*06.유저수 / 오늘~  1년전까지 / 달별 플레이사람*

~~~
select month(gi.end_time) as month ,count(*) as cnt from GAME_INFO as gi inner join GAME_RESULT as gr on gi.game_id = gr.game_id  where gi.end_time > date_sub(now(),INTERVAL 1 year)  group by month(gi.end_time) 
~~~

***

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


####*08.팀수  /최근 오늘만 / 시간대별 플레이한 팀수*

~~~
select hour(gi.end_time)as hour ,count(*) as cnt from GAME_INFO as gi where gi.end_time > curdate() group by hour(gi.end_time)
~~~

***


####*09.팀수 /최근 한달간 / 일별 플레이한 팀수*

~~~
select day(gi.end_time)as day,count(*) as cnt from GAME_INFO as gi where gi.end_time > date_sub(now(),INTERVAL 1 month)  group by day(gi.end_time)
~~~

***


####*10.팀수  /최근 1년간 / 달별 플레이한 팀수*
~~~
select month(gi.end_time)as month,count(*) as cnt from GAME_INFO as gi where gi.end_time > date_sub(now(),INTERVAL 1 year)  group by month(gi.end_time)
~~~

####*11. [batch] datilyWorker  /최신플레이 타임이 최근 1주간 인사람 => active유저
~~~
select * from (select MAX(gi.end_time) as recentTime,u.user_id from USER as u inner join GAME_RESULT as gr on u.user_id = gr.user_id inner join GAME_INFO as gi on gi.game_id = gr.game_id group by u.user_id) as rt where rt.recentTime > DATE_SUB(CURDATE() , INTERVAL 7 DAY)
~~~

####*12. [batch] datilyWorker  /최신플레이 타임이 최근 1주가 넘은사람 => inActive유저
~~~
select * from (select MAX(gi.end_time) as recentTime,u.user_id from USER as u inner join GAME_RESULT as gr on u.user_id = gr.user_id inner join GAME_INFO as gi on gi.game_id = gr.game_id group by u.user_id) as rt where rt.recentTime < DATE_SUB(CURDATE() , INTERVAL 7 DAY)
~~~