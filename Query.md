#DASHBOARD_QUERY

####*오늘 앱 설치수*
~~~
select count(*) as todayInstalled from TEAM WHERE DATE(TEAM.team_joined_time) = CURDATE() 
~~~


####*오늘 게임 플레이수 (start_time기준)*
~~~
select count(*) as todayPlay from GAME_INFO WHERE DATE(GAME_INFO.start_time) = CURDATE()
~~~