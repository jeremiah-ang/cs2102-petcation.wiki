Template of a typical retrieve page
```php
<head>
	<?php
		$page_info = print_retrieve_header (__FILE__);
		$fn_name = "bidOnClick";
		make_retrieved_onClick($page_info, $fn_name, "/create/bids.create.php");
	?>
</head>
<body>
	<h1> <?= gettitle($page_info['pageinfo'])  ?> </h1>
	<?php
		retrieve_table("select all unwon services", 
				[], 
				[make_custom_col_link ("Bid", $fn_name)]);
	?>
</body>
```

### Explaination
```php
$page_info = print_retrieve_header (__FILE__);
```
This is mandatory for all retrieve page, it parses several necessary values of a page
```php
$fn_name = "bidOnClick";
make_retrieved_onClick($page_info, $fn_name, "/create/bids.create.php");
```
If you want to add actions for each row, you can create the action this way. 
```php
retrieve_table("select all unwon services", 
		[], 
		[make_custom_col_link ("Bid", $fn_name)]);
```
Generate the table this way, the 3 arguments are:
1. the sql query to be executed to get the values, i.e. `SELECT * FROM Service WHERE userid = $1`
2. a list of dictionary for the sql query, i.e. `[['userid' => 'u1']]
3. this is where you add your custom links