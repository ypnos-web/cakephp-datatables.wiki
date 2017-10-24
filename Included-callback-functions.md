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
		[
			'title' => __('Name'),
			'name' => 'Users.name',
			'data' => 'name',
			'className' => 'text-primary',
		],
		[
			'title' => __('Address'),
			'name' => 'Users.address',
			'data' => 'address'
		],
		[
			'title' => __('Mobile No'),
			'name' => 'Users.mobile_no',
			'data' => 'mobile_no',
		],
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