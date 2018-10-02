# Code Sections
If you want to add an extra code in header, footer or anywhere, you can add it using **require_once('resources.php');** avobe **get_header();** _(or include('header.php') in standalone)_ and put the code between them to get it working.

```
<?php require_once('resources.php'); ?>
<?php php::section('header','start'); ?>
<style type="text/css">
body{
	background: #FF0000;
}
</style>
<script type="text/javascript">
	alert("My Alert!");
</script>
<?php php::section('header','end'); ?>
<?php get_header(); ?>
...
```