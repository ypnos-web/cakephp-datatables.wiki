First off thanks for creating a great plugin for CakePHP and for continuing to support it. I am new to CakePHP and am trying to incorporate Datatables. I have followed the Quick Guide and have had some success, but I am running into a wall. When defining my datatable options in the view if I leave 'deferLoading' on the table is created, but once I try to search or reorder I get an error, "Column ordering requested, but no column definitions provided." To get it to work defined the columns in my controller and it worked perfectly. I would like create an additional column for actions; Edit, Delete, and View. Since I defined the columns in my controller i can't access the callback helper. The error I get is,

"Call to undefined method DataTables\Controller\Component\DataTablesComponent::callback()"

Here is working my view
<?php
$options = [
    'ajax' => [
		'url' =>  $this->Url->build() 
	],
    'data' => $data,
    'deferLoading' => $data->count(),
    'columns' =>  $columns
];
echo $this->DataTables->table('company', $options, ['class' => 'display']);
?>

my controller 
    public function index()
    {

		$columns =  [
        [
	    'title' => __('CO_KEY'),
            'field' => 'COMPANY.CO_KEY',
            'data' => 'CO_KEY'
        ],
        [
            'title' => __('CO_NM'),
            'field' => 'COMPANY.CO_NM',
            'data' => 'CO_NM'
        ],
        [
            'title' => __('DEPT_CD'),
            'field' => 'COMPANY.DEPT_CD',
            'data' => 'DEPT_CD'
        ]
    ];

		$data = $this->DataTables->find('COMPANY','all',
			['fields'=>['CO_KEY','CO_NM','DEPT_CD','DEL_FLAG'],
			'conditions' => ['or' =>[['DEL_FLAG !=' => 'D'],['DEL_FLAG IS NULL']]], 
			'order' => ['CO_KEY' => 'asc']], 
			$columns);
		$this->set('data', $data);
		$this->set('columns', $columns);
		$this->set('_serialize', array_merge($this->viewVars['_serialize'], ['data']));
    
    }


How can I access the callback functions in the Controller, I know it goes against CakePHP conventions. Also why doesn't datatables work with deferLoading off when I define the column options in the view. 

Non working code:

controller
 public function index()
    {
     $data = $this->DataTables->find('COMPANY','all',
			['fields'=>['CO_KEY','CO_NM','DEPT_CD','DEL_FLAG'],
			'conditions' => ['or' =>[['DEL_FLAG !=' => 'D'],['DEL_FLAG IS NULL']]], 
			'order' => ['CO_KEY' => 'asc']]);
		$this->set('data', $data);
		$this->set('_serialize', array_merge($this->viewVars['_serialize'], ['data']));
}

view
$options = [
	'ajax' => [
		'url' => $this->Url->build() // current controller, action, params
	],
	'data' => $data,
	'deferLoading' => $data->count(), // https://datatables.net/reference/option/deferLoading
	'columns' => [
		[
			'title' => __('CO_KEY'),
			'data' => 'CO_KEY'
		],
		[
			'title' => __('CO_NM'),
			'data' => 'CO_NM'
		],
		[
			'title' => __('DEPT_CD'),
			'data' => 'DEPT_CD'
		]
	],
	'order' => [0, 'asc']
];
echo $this->DataTables->table('company', $options, ['class' => 'table table-striped'])