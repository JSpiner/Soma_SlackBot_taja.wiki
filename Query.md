#DASHBOARD_QUERY

####*오늘 앱 설치수*
~~~
select count(*) as todayInstall from TEAM WHERE DATE(TEAM.team_joined_time) = CURDATE() 
~~~


####*오늘 게임 플레이수 (game_start_time기준)*
~~~
select count(*) as todayPlay from GAME_INFO WHERE DATE(GAME_INFO.start_time) = CURDATE()
~~~

####*비활성 유저 수 (game_end_time기준 7 일이상으로 접속 x)*
~~~
select count(*) as inactiveUsers from USER as u inner join GAME_RESULT as gr on u.user_id = gr.user_id inner join GAME_INFO as ga WHERE ga.end_time<DATE_SUB(CURDATE(), INTERVAL 7 DAY) 
~~~

####*비활성 팀 수 (game_end_time기준 7 일이상 게임정보가 x)* 
++ 아래쿼리에서 isInActive 벨류를 모두 더해주면 비활성화 팀 수 가 된다.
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

