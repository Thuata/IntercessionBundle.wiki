# Create a class

To create a class instanciate a new ```Thuata\IntercessionBundle\Intercession\IntercessionClass``` :

```php
$class = new \Thuata\IntercessionBundle\Intercession\IntercessionClass();
```

Quite simple. Let's define our class. A class as always a name.

It can :
- have a namespace
- have properties
- have methods (well a class without any method is not very usefull...)
- extend another class
- implement interfaces
- use traits
- have a PHPDoc description
- have a PHPDoc author

For methods and properties refere to the corresponding wiki sections
([here for methods](usage-method) and [here for properties](usage-properties)

Lets start :

## Define a name :

```php
$class->setName('Foo'); // I guess you are following
```

## Define a namespace :

```php
$class->setNamespace('\\Bar\\Baz'); // the fully qualified name will be : \Bar\Baz\Foo
```

## Extend a class :

```php
$class->setExtends('\\Fully\\Qualified\\Name\\AbstractClass'); // Need explanations ?
```

This will define a "use" bellow the namespace. Here the result will be :

```php
namespace \Bar\Baz;

use \Fully\Qualified\Name\AbstractClass;

class Foo extends AbstractClass
{
}
```

To avoid "use" mismatch with the class name you can define an alias for the extended class :

```php
$class->setExtends('\\Fully\\Qualified\\Name\\AbstractClass', 'MyAbstractClass'); // MyAbstractClass will be the alias
```

This will define a "use" bellow the namespace with the alias. Here the result will be :

```php
namespace \Bar\Baz;

use \Fully\Qualified\Name\AbstractClass as MyAbstractClass;

class Foo extends MyAbstractClass
{
}
```

## Implement interfaces

```php
$class->addInterface('\\Fully\\Qualified\\Name\\Interface');
$class->addInterface('\\An\\Other\\Interface\\Implemented');
```

This will define a "use" bellow the namespace. Here the result will be :

```php
namespace \Bar\Baz;

use \Fully\Qualified\Name\Interface;
use \An\Other\Interface\Implemented;

class Foo implements Interface, Implemented
{
}
```

To avoid "use" mismatch with the class name you can define an alias for the implemented interfaces :

```php
$class->addInterface('\\Fully\\Qualified\\Name\\Interface\\Implemented');
$class->addInterface('\\An\\Other\\Interface\\Implemented', 'OtherInterface');
```

This will define a "use" bellow the namespace with the alias. Here the result will be :

```php
namespace \Bar\Baz;

use \Fully\Qualified\Name\Interface\Implemented;
use \An\Other\Interface\Implemented as OtherInterface;

class Foo implements Implemented, OtherInterface
{
}
```

## Use traits

```php
$class->addTrait('\\Fully\\Qualified\\Name\\Trait');
$class->addTrait('\\An\\Other\\Trait\\Used');
```

This will define a "use" bellow the namespace. Here the result will be :

```php
namespace \Bar\Baz;

use \Fully\Qualified\Name\Trait;
use \An\Other\Trait\Used;

class Foo
{
    use Trait;
    use Used;
}
```

To avoid "use" mismatch with the traits names you can define an alias for the used traits :

```php
$class->addInterface('\\Fully\\Qualified\\Name\\Trait\\Used');
$class->addInterface('\\An\\Other\\Trait\\Used', 'OtherTrait');
```

This will define a "use" bellow the namespace with the alias. Here the result will be :

```php
namespace \Bar\Baz;

use \Fully\Qualified\Name\Trait\Used;
use \An\Other\Trait\Used as OtherTrait;

class Foo
{
    use Used;
    use OtherTrait;
}
```

## Set authors

Even thought the code is generated, somebody _wrote_ the __code__ that _used_ the __code__ that _generated_ the __code__ !

```php
$class->addAuthor('Jean-Pierre Andrevon'); // Only the name
$class->addAuthor('Pierre Bordage', 'pierre.bordage@domain.tld'); // The name and the email
$class->addAuthor(null, 'rene.barjavel@domain.tld'); // Only the email
```

The result will be :

```php
/**
 * @author Jean-Pierre Andrevon
 * @author Pierre Bordage <pierre.bordage@domain.tld>
 * @author <rene.barjavel@domain.tld>
 */
class Foo
{
}
```

## Set a description

Well Sometimes it is usefull no ? You're right, it is _always_ usefull.


```php
$class->setDescription('This is a wonderfull Foo Class that does magic and was auto-generated'); // single line
$class->setDescription(<<<EOL
This is a wonderfull Foo Class
that does magic and
was auto-generated
EOL); // multi line
```

The result will be :

```php
/**
 * This is a wonderfull Foo Class
 * that does magic and
 * was auto-generated
 */
class Foo
{
}
```