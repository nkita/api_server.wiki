
test.php
``` 
<html>
<head><title>postgresql_search.html</title></head>
<body>
<?php
  $dbconn = pg_connect("host=localhost port=5432 user=test password=test dbname=db_test");
   
  if (!($cn = $dbconn)) {
    echo "connect error\n";
  } else {
    echo "connect ok\n";
    $sql = "SELECT * FROM t_test";
    $result = pg_query($dbconn, $sql);
    $cnt = pg_num_rows($result);
    print("$cnt 件ヒットしました。<br />");

    pg_close($dbconn);
  }
?>
<table border="1">
  <tr>
    <td>key</td>
    <td>data1</td>
    <td>data2</td>
    <td>data3</td>
  </tr>
  <?php 
    print(pg_field_name($result,1));
    print(pg_fetch_assoc($result));
    for ( $i = 0; $i<$cnt; $i++){
      $row = pg_fetch_row($result, $i);
	echo "
	<tr>
		<td>$row[0]</td>
		<td>$row[1]</td>
		<td>$row[2]</td>
		<td>$row[3]</td>
	</tr>";
    }
  ?>
</table>
</body>
</html>
```