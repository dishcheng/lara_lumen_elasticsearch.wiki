Welcome to the lara_lumen_elasticsearch wiki!

## Installation
```
composer require dishcheng/lara_lumen_elasticsearch
```

## Configuration
config/elasticsearch.php
```
<?php
return [
    //https://www.elastic.co/guide/en/elasticsearch/client/php-api/current/configuration.html#_building_the_client_from_a_configuration_hash
    'client_config_param'=>[
        'hosts'=>[
            [
                'host'=>'localhost',
                'port'=>'9200',
                'scheme'=>'http',
                'path'=>'',
                'user'=>'',
                'pass'=>''
            ],
        ],
        'retries'=>1,
    ]
];

```

If in lumen 6.x
add codes to bootstrap/app.php 
```php
$app->configure('elasticsearch');
$app->register(\DishCheng\LaraLumenElasticSearch\LaraElasticSearchProvider::class);
```

If laravel 
```
 php artisan vendor:publish --provider="DishCheng\LaraLumenElasticSearch\LaraElasticSearchProvider"
```

## Usage
### Set Model
```php
<?php

namespace App\Models;

use DishCheng\LaraLumenElasticSearch\ElasticquentTrait;
use Illuminate\Database\Eloquent\Model;

class Order extends Model
{
    use ElasticquentTrait;
    protected $keyType='string';

    protected $table='orders';
    
    /**
     * setIndexName
     * @return string
     */
    public function indexName()
    {
        return 'order_index';
    }

    /**
     * set es connect if not use config setting
     */
//    public $es_config=[
//        'hosts'=>[
//            [
//                'host'=>'localhost',
//                'port'=>'9200',
//                'scheme'=>'http',
//                'path'=>'',
//                'user'=>'',
//                'pass'=>''
//            ],
//        ],
//        'retries'=>1,
//    ];

    /**
     * The elasticsearch index settings.
     * @var array
     */
    protected $indexSettings=[
//        'analysis'=>[
//        ],
    ];

    /*
     * Set Mapping
     */
    protected $mappingProperties=[
        'username'=>[
            'type'=>'keyword',
        ],
        'phone'=>[
            'type' => 'text',
            'analyzer' => 'standard'
        ],
    ];
}
```



### Create es index
```php
Order::createModelIndex(2, 0);
```

### Delete es index
```php
Order::deleteModelIndex();
```

### Index all documents
use `chunkBy`
```php
Order::allReIndex(3000, 'created_at',$columns=['*'],$connection='');
```

### Index some documents
```php
$orders=Order::whereDate('created_at','>','2020-01-01')->get();
$res=$orders->addDocumentsToIndex();
```

### Delete some documents from index
```php
$orders=Order::whereDate('created_at','>','2020-01-01')->get();
 $res=$orders->deleteDocsFromIndex();
```

### Get document by key or fail
```php
$res1=Order::getDocumentByKeyOrFail('xxxxxx');
```

### Update partial document by key or fail
```php
Order::updatePartialDocumentByKeyOrFail('xxxxxx',
[
  'phone'=>'13000000000'
]);
```

### Update or index document by key
```php
Order::updatePartialOrAddDocumentByKey('xxxxxx',
[
 'phone'=>'13000000000',
]);
```

### Get index mapping
```php
Order::getModelMapping();
```

### Update index mapping
```php
Order::updateMapping();
```

### Check index mapping exists
```php
Order::mappingExists();
```

### Query data
```php
        $res=(Order::searchByQuery([
            'constant_score'=>[
                'filter'=>[
                    'term'=>[
                        'username'=>'Mr.Cai'
                    ]
                ]
            ],
        ], [
            'size'=>10,
            'from'=>0,
            '_source'=>[
                'include'=>["id", "username", "phone", 'travel_date'],
            ],
            "sort"=>[
                //order column only mapping type is date or int
                //once sort , return `_score` will be null
                'travel_date'=>[
                    'order'=>'desc'//or asc
                ]
            ],
//            "highlight"=>[
//                "pre_tags"=>["<tag1>"],
//                "post_tags"=>["</tag1>"],
////                "number_of_fragments"=>3,
////                "fragment_size"=>150,
//                "fields"=>[
//                    'username'=>[
//                        'type'=>'plain'
//                    ]
//                ]
//            ],
        ]));
dd($res, $res->getItems(), $res->totalHitsNumber(), $res->maxScore(),$res->getAggregations(),$res->getHits(),$res->took());
```