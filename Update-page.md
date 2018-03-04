## Template

```php
<body>
	<h1> <?= $title ?> </h1>

	<?php
		CREATE_UPDATE_TABLE ($_POST, "select * from $tablename with key", $crud, $tablename);
		handle_submit ($_POST, $crud);
	?>
	<script>
		var formOnSubmit = createOnSubmit(<?= "'" . $tablename . "'" ?>);
	</script>
</body>

```
## Explaination

```php
CREATE_UPDATE_TABLE ($_POST, "select * from $tablename with key", $crud, $tablename);
handle_submit ($_POST, $crud);
```
`CREATE_UPDATE_TABLE` creates the table itself, where $crud is the arguments needed for the sql query and $tablename is the name of the table.

```javascript
<script>
	var formOnSubmit = createOnSubmit(<?= "'" . $tablename . "'" ?>);
</script>
```
This script is currently not in use, but useful if you ever want to do some checking with javascript