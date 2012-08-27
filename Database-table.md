<table style="" cellpadding="5">
<tr><td>
<table border="1" rules="rows" style="font-size:small;">
	<th colspan="4" style="text-align:left;background:#fa8072">records</th>
		<tr>  <td style="background:#ffc090;">
		id_record</td> <td colspan="2"><i>integer primary key autoincrement<i></td> <td></td>  </tr>
	<tr>  <td>date</td> <td><i>date<i></td> <td></td> <td></td>  </tr>
	<tr>  <td style="background:#BADD72;">sport</td> <td><i>integer<i></td> <td></td> <td></td> 
	<tr>  <td>distance</td> <td><i>float<i></td>    <td>[km]</td> <td></td>  </tr>
	<tr>  <td>time</td> <td><i>varchar(200)<i></td> <td>[s], to be outdated</td> <td></td>  </tr>
	<tr>  <td>beats</td> <td><i>float<i></td>       <td>[bpm]</td> <td></td>  </tr>
	<tr>  <td>average</td> <td><i>float<i></td> <td>[km/h]</td> <td></td>  </tr>
	<tr>  <td>calories</td> <td><i>int<i></td> <td>[kcal]</td> <td></td>  </tr>
	<tr>  <td>comments</td> <td><i>text<i></td> <td></td> <td></td>  </tr>
	<tr>  <td>gpslog</td> <td><i>varchar(200)<i></td> <td></td> <td></td>  </tr>
	<tr>  <td>title</td> <td><i>varchar(200)<i></td><td></td> <td></td>  </tr>						
	<tr>  <td>upositive</td> <td><i>float<i></td> <td>[m] total ascent</td> <td></td>  </tr>
	<tr>  <td>unegative</td> <td><i>float<i></td>   <td>[m] total descent</td> <td></td>  </tr>			
	<tr>  <td>maxspeed</td> <td><i>float<i></td>    <td>[km/h]</td> <td></td>  </tr>
	<tr>  <td>maxpace</td> <td><i>float<i></td>     <td>[min/km] decimal</td> <td></td>  </tr>
	<tr>  <td>pace</td> <td><i>float<i></td> <td>[min/km] decimal</td> <td></td>  </tr>
	<tr>  <td>maxbeats</td> <td><i>float<i></td> <td>[bpm]</td> <td></td>  </tr>
	<tr>  <td>date_time_utc</td> <td><i>varchar2(20)<i></td> <td></td> <td></td>  </tr>
	<tr>  <td>date_time_local</td> <td><i>varchar2(20)<i></td> <td></td> <td></td>  </tr>
	<tr>  <td>duration</td> <td><i>integer<i></td>  <td>[s] </td> <td></td>  </tr>
</table>
</td><td valign="top">
<table border="1" rules="rows" style="font-size:small;">
	<th colspan="4" style="text-align:left;background:#9ACD32;">sports</th>
	<tr>  <td style="background:#BADD72;">id_sports</td> <td colspan="2"><i>integer primary key autoincrement<i></td> <td></td>  </tr>	

	<tr>  <td>name</td> <td><i>varchar(100)<i></td> <td></td> <td></td>  </tr>
	<tr>  <td>weight</td> <td><i>float<i></td> <td>[kg] extra weight</td> <td></td>  </tr>
	<tr>  <td>met</td> <td><i>float<i></td> <td></td> <td></td>  </tr>
	<tr>  <td>max_pace</td> <td><i>integer<i></td> <td>max. to be displayed </td> <td></td>  </tr>
</table>
<br>
<table border="1" rules="rows" style="font-size:small;">
	<th colspan="4" style="text-align:left;background:#87ceeb;">laps</th>
	<tr>  <td style="background:#a7eefb;">id_lap</td> <td colspan="2"><i>integer primary key autoincrement<i></td> <td></td> </tr>	
	<tr>  <td>elapsed_time</td> <td><i>varchar(20)<i></td> <td></td> <td></td>  </tr>
	<tr>  <td style="background:#ffc090;">record</td> <td><i>integer<i></td> <td></td> <td></td>  </tr>
	<tr>  <td>end_lon</td> <td><i>float<i></td> <td></td> <td></td>  </tr>
	<tr>  <td>start_lon</td> <td><i>float<i></td> <td></td> <td></td>  </tr>
	<tr>  <td>start_lat</td> <td><i>float<i></td> <td></td> <td></td>  </tr>	
	<tr>  <td>lap_number</td> <td><i>integer<i></td> <td></td> <td></td>  </tr>
	<tr>  <td>end_lat</td> <td><i>float<i></td> <td></td> <td></td>  </tr>
	<tr>  <td>distance</td> <td><i>float<i></td> <td>[m]</td> <td></td>  </tr>
	<tr>  <td>calories</td> <td><i>int<i></td> <td>[kcal]</td> <td></td>  </tr>
	<tr>  <td>laptrigger</td> <td><i>varchar(9)<i></td> <td>manual/hr/time/distance/location</td> <td></td>  </tr>
	<tr>  <td>intensity</td> <td><i>varchar(7)<i></td> <td>active/rest</td> <td></td>  </tr>
	<tr>  <td>avg_hr</td> <td><i>int<i></td> <td>[bpm]</td> <td></td>  </tr>
	<tr>  <td>max_hr</td> <td><i>int<i></td> <td>[bpm]</td> <td></td>  </tr>
	<tr>  <td>max_speed</td> <td><i>float<i></td> <td>[m/s]</td> <td></td>  </tr>
</table>
</td>
<td valign="top">
<table border="1" rules="rows" style="font-size:small;">
	<th colspan="4" style="text-align:left;background:#e25dcf;">equipment</th>
	<tr>  <td style="background:#f1b3e9;">id</td> <td colspan="2"><i>integer primary key autoincrement<i></td> <td></td> </tr>	
	<tr>  <td>description</td> <td><i>varchar(200)<i></td> <td></td> <td></td>  </tr>
	<tr>  <td>active</td> <td><i>boolean<i></td> <td></td> <td></td>  </tr>
	<tr>  <td>life_expectancy</td> <td><i>int<i></td> <td>[km]</td> <td></td>  </tr>
	<tr>  <td>prior_usage</td> <td><i>int<i></td> <td>[km]</td> <td></td>  </tr>	
	<tr>  <td>notes</td> <td><i>text<i></td> <td></td> <td></td>  </tr>
</table>
<br>
<table border="1" rules="rows" style="font-size:small;">
	<th colspan="4" style="text-align:left;background:#cc478f;">record_equipment</th>
	<tr>  <td style="background:#de8ab8;">id</td> <td colspan="2"><i>integer primary key autoincrement<i></td> <td></td> </tr>	
	<tr>  <td style="background:#ffc090;">record_id</td> <td><i>int<i></td> <td></td> <td></td>  </tr>
 	<tr>  <td style="background:#f1b3e9;">equipment_id</td> <td><i>int<i></td> <td></td> <td></td>  </tr>
</table>
</td>

</tr>
<tr><td valign="top">
<table border="1" rules="rows" style="font-size:small;">
	<th colspan="4" style="text-align:left;background:#ddd;">waypoints</th>
	<tr>  <td style="background:#f3f3f3;">id_waypoint</td> <td colspan="2"><i>integer primary key autoincrement<i></td> <td></td>  </tr>	
	<tr>  <td>lat</td> <td><i>float<i></td> <td></td> <td></td>  </tr>
	<tr>  <td>lon</td> <td><i>float<i></td> <td></td> <td></td>  </tr>
	<tr>  <td>ele</td> <td><i>float<i></td> <td>[m] elevation</td> <td></td>  </tr>
	<tr>  <td>comment</td> <td><i>varchar(240)<i></td> <td></td> <td></td>  </tr>
	<tr>  <td>time</td> <td><i>date<i></td> <td></td> <td></td>  </tr>
	<tr>  <td>name</td> <td><i>varchar(200)<i></td> <td></td> <td></td>  </tr>
    <tr>  <td>sym</td> <td><i>varchar(200)<i></td> <td></td> <td></td>  </tr>
</table>
</td>
<td valign="top">
<table border="1" rules="rows" style="font-size:small;">
	<th colspan="4" style="text-align:left;background:#ddd;">athletestats</th>
	<tr>  <td style="background:#f3f3f3;">id_athletestat</td> <td colspan="2"><i>integer primary key autoincrement<i></td> <td></td> </tr>	
	<tr>  <td>weight</td> <td><i>float<i></td> <td>[kg]</td> <td></td>  </tr>
	<tr>  <td>bodyfat</td> <td><i>float<i></td> <td></td> <td></td>  </tr>
	<tr>  <td>restinghr</td> <td><i>integer<i></td> <td>[bpm]</td> <td></td>  </tr>
	<tr>  <td>date</td> <td><i>date<i></td> <td></td> <td></td>  </tr>
	<tr>  <td>maxhr</td> <td><i>integer<i></td> <td>[bpm]</td> <td></td>  </tr>
</table>
</td>
</tr>
</table>