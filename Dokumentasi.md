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

Factory Class
----------------------
```php

//function in the factory 

1 . set_id($id)  // set HTML ID   string $id

2 . set_attributes($attributes) // set HTML attributes  array $attributes 

3 .  set_classes($class) // set HTML attributes class    array $class

4 .  add_class($class) //  add HTML attributes class   array $class

5 . add_attributes($name,$value) // add HTML attributes  string $name , string $value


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

echo $bootstrap->alert->success($label)->dismissible()->render();


/**
* contoh dengan tambahan title, icon 
* 
*/

echo $bootstrap->alert->title('string_title')->dismissible()->icon('glyphicon glyphicon-exclamation-sign')->error(array(
                'string_field1',
                'string_field2'
            ))->render();
```

Jumbotron
----------------------
```php


echo $bootstrap->jumbotron->build('header','Description')->set_id('id_name_for_style_css')->link('label','link (exp: http://www.o2system.com/class/o2bootstrap)','bootstrap_style (exp: danger, info, success, etc..)')->render();
```

Panel
----------------------
```php
/**
* style : danger, success, info , warning, default, primary
*/

echo $bootstrap->panel->error('string_heading')->content('string_content')->footer('string_footer')->render();
```

Input
----------------------
```php

/**
* for all input type 
*/
echo $bootstrap->input->build('string_label','string_name')->radio('string_value')->render();

//Input Addon
//Inisialisasi class input
use O2System\Bootstrap\Factory\Input;

$input= new Input;
$content = $input->build('string_label','string_name')->text('string_value')->render();
$bootstrap->addon->large($content)->prepend('@')->render();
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
* style : danger, info, success, warning, default, primary
*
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

function list : larage(), small().

```

Tabs
----------------------
```php
                      $tabsdata = array(
                            array('link'=>'home',
                                'content'=>content_home,
                                'icon'=>'glyphicon glyphicon-remove'),
                            array('link'=>'profile',
                                'content'=>content_profile,
                                'icon'=>'glyphicon glyphicon-plus'),
                            array('link'=>'message',
                                'content'=>content_mesage,
                                'icon'=>'glyphicon glyphicon-music')
                            );

 echo $bootstrap->tabs->standard($tabsdata)->render();

//function list: 

1 . standard() //for bootstrap tabs standard 

2 . pills() // for bootstrap tabs pilss

```

Navbar
----------------------
```php

struktur array untuk sub menu
$child = array(
                    array('name'=>'drop1','link'=>'#','type'=>'header'),
                    array('name'=>'drop2','link'=>'#','type'=>''));

             $bootstrap->navbar->add_class('navbar-right');
        echo $bootstrap->navbar->nav(array(array('name'=>'home','attr'=>['link'=>'#','class'=>'page-scroll']),
                                        array('name'=>'page1','attr'=>['link'=>'#','class'=>'page-scroll']),
                                        array('name'=>'page2','attr'=>['link'=>'#','class'=>'page-scroll'],'child'=>$child),
                                        array('name'=>'page3','attr'=>['link'=>'#','class'=>'page-scroll'])
                                        ))
                                ->render();

$bootstrap->navbar->add_class('navbar-right');
        echo $bootstrap->navbar->inverse(array(array('name'=>'home','attr'=>['link'=>'#','class'=>'page-scroll']),
                                        array('name'=>'page1','attr'=>['link'=>'#','class'=>'page-scroll']),
                                        array('name'=>'page2','attr'=>['link'=>'#','class'=>'page-scroll'],'child'=>$child),
                                        array('name'=>'page3','attr'=>['link'=>'#','class'=>'page-scroll'])
                                        ))
                                ->render();

//function list :  

1 . default() //for default bootstrap navbar 

2 . inverse() // for inverse bootrap navbar

3 . top() // for bootstrap top navbar position

4 . bottom() // for bootstrap bottom navbar position

5 . brand() // for brand or title in navbar 

5 . nav() // just list HTML structure  

```

Image
----------------------
```php
echo $bootstrap->image->circle('image_link','style')->render();

function list :

1 . circle() //for bootstrap image circle

2 . reounded() // for bootstrap image rounded

3 . responsive() // for bootstrap image responsive  

```

Link
----------------------
```php
/**
* style :  danger, info, success, warning, default, primary
*/
echo $bootstrap->button->danger('string_label','type(button or submit)')->href('string_link')->icon('glyph , fa etc..')->render();


function list : large(), small(), tiny(), icon(), tiny(), medium(), block(), disable(), active(), left(), right()
```

Button
----------------------
```php
/**
* style :  danger, info, success, warning, default, primary
*/
echo $bootstrap->button->danger('string_label','type(button or submit)')->large()->icon('glyph , fa etc..')->render();


function list : large(), small(), tiny(), icon(), tiny(), medium(), block(), disable(), active(), left(), right()


// Button dropdown & dropup

//structure array for dropdown and dropup menu
        $drop = array(
                        array('name'=>'Header',
                                'link'=>'#',
                                'divider'=>'',
                                'header'=>TRUE),
                        array('name'=>'DIVIDer',
                                'link'=>'#',
                                'divider'=>TRUE,
                                'disable'=>''
                                ),
                        array('name'=>'Disable',
                                'link'=>'#',
                                'disable'=>TRUE,
                                'divider'=>''
                                )
                    );

/**/exp dropup
echo $bootstrap->button->danger('string_label')->icon('glyphicon glyphicon-envelope')->dropup($drop)->render();

/**/exp dropdown
echo $bootstrap->button->danger('string_label')->icon('glyphicon glyphicon-envelope')->dropdown($drop)->render();

//Button Group
/**/structure array for button group
        $button = array(array('name'=>'1','style'=>'danger','type'=>'button'),
                        array('name'=>'2','style'=>'success','type'=>'submit'));
$bootstrap->button->group($button,'postion: left or right');


//Button Toolbar
/**
* structure array for button toolbar
*/
$button = array(
            array(
                array(
                    array('name'=>'1','style'=>'danger','type'=>'button'),
                    array('name'=>'5','style'=>'info','type'=>'button'))),
            array(
                array(
                    array('name'=>'2','style'=>'success','type'=>'submit')))
            );

$bootstrap->button->toolbar($button,'left');


```

Table
----------------------
```php
$bootstrap->table->set_headers(['id' => 'ID', 'title' => 'Title']);
$bootstrap->table->set_rows(array(
                               array(
                                     'id' => 1,
                                     'title' => 'Testing'
                                   ),
                              array(
                                     'id' => 2,
                                     'title' => 'Testing 2'
                                    )
                           ));
$bootstrap->table->striped()->responsive();
echo $bootstrap->table->render();
```


Form
----------------------
```php
//structure array for form
        $form_field = array(
                array('label'=>'Nama Depan','name'=>'first_name','type'=>'text','value'=>''),
                array('label'=>'Nama Belakang','name'=>'last_name','type'=>'text','value'=>''),
                array('label'=>'Email','name'=>'email','type'=>'email','value'=>''),
                array('label'=>'Password','name'=>'password','type'=>'password','value'=>'')

            );

        $action = 'www.o2system.com/form';
        $method = 'post';

example inline form
---

echo $bootstrap->form->inline($form_field,$action,$method)->set_id('form-user')->render();

function list : horizontal() & vertical()
```
