# JS Paginator
CSS to apply the jQuery JSpaginator
```css
/* JS Paginator */
.JSpaginator {
	width: 100%;
	height: 50px;
	float: left;
	display: table;
}
.JSpaginator .JSpageItems {
	display: table-cell;
	vertical-align: middle;
	text-align: center;
}
.JSpaginator .JSpageItems .JSpageGroup {
	display: inline;
}
.JSpaginator .JSpageItems .JSpageGroup.JSpageGroupPrev:after,
.JSpaginator .JSpageItems .JSpageGroup.JSpageGroupNext:before{
	content: '•••';
	vertical-align: bottom;
}
.JSpaginator .JSpageItems a,
.JSpaginator .JSpageItems a:hover,
.JSpaginator .JSpageItems a:visited {
	display: none;
	color: gray;
	font-size: 24px;
	font-family: 'OpenSans';
	vertical-align: middle;
	padding: 5px 8px;
	cursor: pointer;
}
.JSpaginator .JSpageItems .JSpageGroup.JSpageActive a,
.JSpaginator .JSpageItems .JSpageGroup.JSpageActive a:hover,
.JSpaginator .JSpageItems .JSpageGroup.JSpageActive a:visited,
.JSpaginator .JSpageItems .JSpageGroup.JSpageActive a:active {
	display: inline-block;
}
.JSpaginator .JSpageItems a.JSpagePrev,
.JSpaginator .JSpageItems a.JSpageNext {
	display: inline-block;
}
.JSpaginator .JSpageItems a:hover,
.JSpaginator .JSpageItems a.JSpageActive {
	color: red;
	font-family: 'OpenSans-Semibold';
}
.JSpaginator .JSpageItems a .glyphicon {
	font-size: 15px;
	vertical-align: middle;
	margin-top: -7px;
}
@media (max-width: $screen-phone) 
{
	.JSpaginator .JSpageItems a,
	.JSpaginator .JSpageItems a:hover,
	.JSpaginator .JSpageItems a:visited,
	.JSpaginator .JSpageItems a:active,
	.JSpaginator .JSpageItems span {
		font-size: 20px;
	}
}
/* JS Paginator */
```

# jQuery Date Picker
Basic CSS to edit datepicker style

```css
/* UI Date Picker Custom */
.ui-datepicker .ui-datepicker-header {
	background: red;
	border-color: red;
	color: white;
}
.ui-datepicker .ui-datepicker-prev span {
	background: url("$global-url/resources/jquery-ui/css/images/ui-icons_ffffff_256x240.png");
	background-position: -80px -192px;
}
.ui-datepicker .ui-datepicker-next span {
	background: url("$global-url/resources/jquery-ui/css/images/ui-icons_ffffff_256x240.png");
	background-position: -48px -192px;
}
.ui-datepicker .ui-datepicker-prev-hover span {
	background: url("$global-url/resources/jquery-ui/css/images/ui-icons_ffffff_256x240.png");
	background-position: -80px -192px;
}
.ui-datepicker .ui-datepicker-next-hover span {
	background: url("$global-url/resources/jquery-ui/css/images/ui-icons_ffffff_256x240.png");
	background-position: -48px -192px;
}
.ui-state-active, 
.ui-widget-content .ui-state-active, 
.ui-widget-header .ui-state-active, 
a.ui-button:active, 
.ui-button:active, 
.ui-button.ui-state-active:hover {
    border: 1px solid red;
    background: red;
    color: black;
}
.ui-state-hover, 
.ui-widget-content .ui-state-hover, 
.ui-widget-header .ui-state-hover, 
.ui-state-focus, 
.ui-widget-content .ui-state-focus, 
.ui-widget-header .ui-state-focus, 
.ui-button:hover, 
.ui-button:focus {
   border: 1px solid red;
    background: red;
    color: white;
}
.ui-datepicker .ui-datepicker-prev-hover.ui-state-hover {
	border: none;
}
.ui-datepicker .ui-datepicker-next-hover.ui-state-hover {
	border: none;
}
.ui-datepicker-title select,
.ui-datepicker-title select option{
	color: black;
}
/* UI Date Picker Custom */
```