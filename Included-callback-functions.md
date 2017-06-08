`<?php

	echo $this->Html->script(WEBROOT.'datatable/media/js/jquery.js');
	echo $this->Html->script(WEBROOT.'datatable/media/js/jquery.dataTables.min.js');
	echo $this->Html->script(WEBROOT.'datatable/media/js/dataTables.bootstrap.min.js');
	echo $this->Html->script('DataTables.cakephp.dataTables.js');
	echo $this->Html->css(WEBROOT.'datatable/media/css/dataTables.bootstrap.css');
	$options = [
		'ajax' => [
			'url' => $this->Url->build(["controller"=>'users','action'=>'ajaxtest']) // current controller, action, params
		],
		'data' => $data,
		'deferLoading' => $data->count(), // https://datatables.net/reference/option/deferLoading
		'columns' => [
			[
				'name' => 'Users.id',
				'data' => 'id',
				'visible' => false,
				'searchable' => false,
			],
			.........
			.........
			.........
			.........
			[
				'title' => __('Action'),
				'name' => 'Users.id',
				'data' => 'id',
				'render' => $this->DataTables->callback("function ( data, type, row ) {
			        return '<button>Add</button><button>Edit</button><button>Delete</button>';
			    }"),
			],
		],
		'order' => [1, 'asc'], // order by username
	];
	echo $this->DataTables->table('users-table', $options, ['class' => 'table table-striped']);
	?>
`