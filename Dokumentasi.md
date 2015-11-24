Cara Install
------------
Cara terbaik untuk menginstall [O2Bootstrap](https://packagist.org/packages/o2system/o2bootstrap) dengan Menggunakan [Composer](https://getcomposer.org)
```
composer require o2system/o2bootstrap:"dev-master"
```

Cara menginisialisasi O2Bootstrap
----------------------
```php

use O2System\Bootstrap;

class Home extends Controller
{
     public function __construct()
    {
        parent::__construct();
    }

    public function form()
    {
         $bootstrap = new Bootstrap;
         $bootstrap->class_builder->function($param)->render();
    }
}

```


Label
----------------------
```php

/**
* pilihan label function primary(), default(), info(), success(), warning(), danger() 
* 
* @param string $label_name  label name 
*/

echo $bootstrap->label->danger($label_name)->render();
```

Badge
----------------------
```php

/**
* pilihan label function primary(), default(), info(), success(), warning(), danger() 
* 
* @param string $label  label
*/

echo $bootstrap->badge->danger($label)->render();
```


Alert
----------------------

```php
/**
* pilihan label function primary(), default(), info(), success(), warning(), danger() 
* 
* @param string $label  label
*/

echo $bootstrap->alert->success($label)->render();


/**
* dismissible function untuk bootstrap dismissible
* 
* @param string $label  label
*/

echo $bootstrap->alert->success($label)->dismissible->render();


/**
* contoh dengan tambahan title, icon 
* 
*/

echo $bootstrap->alert->title('Warning!!!')->dismissible()->icon('glyphicon glyphicon-exclamation-sign')->error(array(
                'require username',
                'require password'
            ))->render();
```

Jumbotron
----------------------
```php

contoh membuat jumbotron

echo $bootstrap->jumbotron->build('content','test')->set_id('test')->link('label','http://www.hsjdjjshjd.com','danger')->render();
```

Panel
----------------------
```php

contoh membuat Panel

echo $bootstrap->panel->error('heading')->content('content')->footer('&copy; o2system.com')->render();
```

Input
----------------------
```php

echo $bootstrap->input->build('label','name')->radio('value')->render();

//Input Addon

$content = $bootstrap->breadcrumb->build($data)->render();
$bootstrap->addon->large($content,'addon')->prepend('@')->render();
```

Breadcrumb
----------------------
```php

struktur array
$data= array(
              array('name'=>'link1',
                    'link'=>'#'),
              array('name'=>'link2',
             'link'=>'#')
        );

echo $bootstrap->breadcrumb->build($data)->render();
```

Progress Bar
----------------------

```php
/**
* @param numeric $value example: 50,80,100
* $flag number $flag 1=active  
*/

echo $bootstrap->progress->danger($value)->striped($flag)->render();
```

Well
----------------------
```php
/**
*@param string $content HTML string
*/
echo $bootstrap->well->large($content)->render();
```

Tabs
----------------------
```php
                      $tabsdata = array(
                            array('link'=>'home',
                                'content'=>$string,
                                'icon'=>'glyphicon glyphicon-remove'),
                            array('link'=>'profile',
                                'content'=>$string,
                                'icon'=>'glyphicon glyphicon-plus'),
                            array('link'=>'message',
                                'content'=>$string,
                                'icon'=>'glyphicon glyphicon-music')
                            );

 echo $bootstrap->tabs->standard($tabsdata)->render();

```

Navbar
----------------------
```php

struktur array untuk sub menu
$child = array(
              array('name'=>'link1',
                    'link'=>'#'),
              array('name'=>'link2',
             'link'=>'#')
        );
echo $bootstrap->navbar->inverse(array(array('name'=>'home','link'=>'#'),
                                        array('name'=>'page1','link'=>'#'),
                                        array('name'=>'page2','link'=>'#','child'=>$child),
                                        array('name'=>'page3','link'=>'#')
                                        ))
                                ->brand('TEST')->render();

```

Image
----------------------
```php
echo $bootstrap->image->circle('image_link','style')->render();
```





