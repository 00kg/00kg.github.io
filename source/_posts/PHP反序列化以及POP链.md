---
title: PHP反序列化以及POP链
date: 2026-12-20 21:42:55
tags:
---

学习理解PHP中的反序列化漏洞以及POP链

## PHP魔术方法

> 我们很少关注魔法方法本来是用于做什么的，最关心的往往是它什么时候会被调用。我们一般会利用魔法方法的特性，一步步的构造并最终让其执行我们想要执行的代码

魔术方法（Magic Methods）是 PHP 面向对象中一类**以双下划线 `__` 开头**的特殊方法。它们不需要手动调用，而是在**特定事件发生时由 PHP 自动触发**，相当于给对象装上了"钩子（Hook）"。

### 速查表

| 魔术方法 | 触发时机 |
| --- | --- |
| `__construct()` | `new` 创建对象时 |
| `__destruct()` | 对象销毁 / 脚本结束时 |
| `__sleep()` | 执行 `serialize()` 前 |
| `__wakeup()` | 执行 `unserialize()` 后 |
| `__serialize()` | PHP 7.4+ 序列化前，优先于 `__sleep` |
| `__unserialize()` | PHP 7.4+ 反序列化时，优先于 `__wakeup` |
| `__toString()` | 对象被当作字符串（`echo`、拼接、`==`、正则） |
| `__invoke()` | 对象被当作函数调用 `$obj()` |
| `__call()` | 调用不存在/不可访问的方法 |
| `__callStatic()` | 静态调用不存在的方法 |
| `__get()` | 读取不存在/不可访问的属性 |
| `__set()` | 给不存在/不可访问的属性赋值 |
| `__isset()` | 对不可访问属性用 `isset()`/`empty()` |
| `__unset()` | 对不可访问属性用 `unset()` |
| `__clone()` | 用 `clone` 复制对象时 |
| `__set_state()` | `var_export()` 导出对象时 |
| `__debugInfo()` | `var_dump()` 对象时 |
| `__autoload()` | 自动加载未定义的类（PHP 7.2 起废弃，用 `spl_autoload_register()`） |

### `__construct()`构造方法

**触发条件**：使用 `new` 关键字创建对象时自动调用。

```php
<?php
class User {
    public $name;
    public $role;

    // 构造方法
    public function __construct($name, $role = "guest") {
        echo "__construct 被触发\n";
        $this->name = $name;
        $this->role = $role;
    }
}

$u = new User("admin", "admin");
echo $u->name, " / ", $u->role, "\n";
?>
```

**输出**：

```log
__construct 被触发
admin / admin
```

- `$u = new User("admin", "admin");` 时自动调用 `__construct()`，把参数赋值给属性
- 构造方法通常用于初始化属性

**特别注意：**

1. **`unserialize()`一般反序列化时反序列化的是实例化好的对象，并不会调用 `__construct()`**
2. 如果子类中定义了构造函数则不会隐式调用其父类的构造函数。要执行父类的构造函数，需要在子类的构造函数中调用 `parent::__construct()`。如果子类没有定义构造函数则会如同一个普通的类方法一样从父类继承（假如没有被定义为 private 的话）。

### `__destruct()` 析构方法

**触发条件**：对象被销毁时自动调用，包括：

- 脚本执行结束
- 对象变量被 `unset()`
- 对象引用计数归零

```php
<?php
class Logger {
    public $message;

    public function __construct($msg) {
        $this->message = $msg;
        echo "对象创建: {$this->message}\n";
    }

    public function __destruct() {
        echo "__destruct 被触发，清理: {$this->message}\n";
    }
}

echo "--- 开始 ---\n";
$l = new Logger("hello");
echo "--- 中间 ---\n";
unset($l);             // 手动销毁，立即触发 __destruct
echo "--- 脚本结束 ---\n";
?>
```

**输出**：

```log
--- 开始 ---
对象创建: hello
--- 中间 ---
__destruct 被触发，清理: hello
--- 脚本结束 ---
```

```php
<?php
class Logger {
    public $message;

    public function __construct($msg) {
        $this->message = $msg;
        echo "对象创建: {$this->message}\n";
    }

    public function __destruct() {
        echo "__destruct 被触发，清理: {$this->message}\n";
    }
}

echo "--- 开始 ---\n";
$l = new Logger("hello");
echo "--- 中间 ---\n";
echo "--- 脚本结束 ---\n";
// 脚本结束触发 __destruct
?>
```

**输出**：

```log
--- 开始 ---
对象创建: hello
--- 中间 ---
--- 脚本结束 ---
__destruct 被触发，清理: hello
```

**注意**：这是POP链中最常用的入口

1. **自动调用**：不需要攻击者显式触发任何东西
2. **必然调用**：只要对象被反序列化出来，脚本结束时就一定会走一遍
3. 如果 `__destruct()` 里存在 `eval($this->xxx)`、`system($this->xxx)` 等危险函数，且属性可控，那就是一个**直接的反序列化 RCE**

### `__clone()` 克隆方法

**触发条件**：使用 `clone` 关键字复制对象时自动调用。

```php
<?php
class Product {
    public $name;

    public function __construct($name) {
        $this->name = $name;
    }

    public function __clone() {
        echo "__clone 被触发\n";
        $this->name = $this->name . "_副本";
    }
}

$p1 = new Product("手机");
$p2 = clone $p1;
echo $p1->name, "\n";   // 手机
echo $p2->name, "\n";   // 手机_副本
?>
```

**输出**：

```log
__clone 被触发
手机
手机_副本
```

> **注意事项**：`clone` 是浅拷贝，对象属性仍指向同一个子对象。在 POP 链中较少见，但某些框架的反序列化 gadget 会用到。

### `__sleep()` 序列化前清理

**触发条件**：执行 `serialize($obj)` 时，如果类定义了 `__sleep()`，会先调用它。

**常规作用**：返回一个数组，指定哪些属性需要被序列化（可以借此清理临时数据、不序列化敏感字段）。

```php
<?php
class User {
    public $username = "admin";
    public $password = "secret123";
    public $tempCache = "临时数据";

    public function __sleep() {
        echo "__sleep 被触发\n";
        // 只序列化 username 和 password，忽略 tempCache
        return array("username", "password");
    }
}

$u = new User();
$s = serialize($u);
echo $s, "\n";
?>
```

**输出**：

```log
__sleep 被触发
O:4:"User":2:{s:8:"username";s:5:"admin";s:8:"password";s:9:"secret123";}
```

**注意事项**：

> 1. `__sleep()` 必须返回**数组**，且数组元素必须是**存在的属性名**，否则会报警告/错误。
> 2. `__sleep()` 在**序列化**时触发

### **`__wakeup()` 反序列化后重建**

**触发条件**：执行 `unserialize()` 成功后立即自动调用。

**常规作用**：重新初始化资源（如数据库连接）、校验对象状态。

```php
<?php
class User {
    public $username = "guest";
    public $isAdmin = false;

    public function __wakeup() {
        echo "__wakeup 被触发\n";
        // 反序列化后强制重置权限，防止越权
        $this->isAdmin = false;
    }

    public function show() {
        echo "用户: {$this->username}, 管理员: ";
        var_dump($this->isAdmin);
    }
}

$payload = 'O:4:"User":2:{s:8:"username";s:5:"admin";s:7:"isAdmin";b:1;}';
$u = unserialize($payload);
$u->show();
?>
```

**输出**：

```log
__wakeup 被触发
用户: admin, 管理员: bool(false)
```

#### CVE-2016-7124：`__wakeup` 绕过

**原理**：当序列化字符串中声明的**属性数量大于实际属性数量**时，`__wakeup()` **不会被执行**，但对象其他属性仍被正常恢复。

- PHP 5：< 5.6.25
- PHP 7：< 7.0.10

<!-- 待补充 -->

### `__serialize()` / `__unserialize()`（PHP 7.4+）

**触发条件**：PHP 7.4 引入的一对新魔术方法，用于替代 `__sleep()` / `__wakeup()`，优先级更高。

```php
<?php
class Data {
    public $a = 1;
    public $b = 2;

    public function __serialize(): array {
        echo "__serialize 被触发\n";
        return ["a" => $this->a];   // 只序列化 a
    }

    public function __unserialize(array $data): void {
        echo "__unserialize 被触发\n";
        $this->a = $data["a"] + 100;
        $this->b = 999;
    }

    public function __wakeup() {
        echo "__wakeup 被触发\n";
        $this->a = 100;
        $this->b = 999;
    }
    public function __sleep() {
        echo "__sleep 被触发\n";
        return array("a");
    }
}

$d = new Data();
$s = serialize($d);
echo $s, "\n";
$d2 = unserialize($s);
var_dump($d2);
?>
```

**输出**：

```log
__serialize 被触发
O:4:"Data":1:{s:1:"a";i:1;}
__unserialize 被触发
object(Data)#2 (2) {
  ["a"]=>
  int(101)
  ["b"]=>
  int(999)
}
```

- `__serialize()` 必须返回数组，`__unserialize()` 接收该数组
- 二者成对出现，且优先级高于 `__sleep()` / `__wakeup()`

### `__toString()` 对象转字符串

**触发条件**：对象被当作字符串使用时自动调用，常见场景：

- `echo $obj` / `print $obj`
- 字符串拼接 `"str" . $obj`
- `preg_match($pattern, $obj)` 等字符串函数
- `==` 与字符串比较
- `str_replace`、`file_exists`（某些场景）

```php
<?php
class Book {
    public $title = "PHP 反序列化";

    public function __toString() {
        echo "__toString 被触发\n";
        return $this->title;
    }
}

$b = new Book();
echo $b, "\n";                       // 直接 echo
echo "书名是: " . $b . "\n";          // 字符串拼接
if ($b == "PHP 反序列化") {            // 与字符串比较
    echo "比较也触发了\n";
}
?>
```

**输出**：

```log
__toString 被触发
PHP 反序列化
__toString 被触发
书名是: PHP 反序列化
__toString 被触发
比较也触发了
```

- 三种场景都触发了 `__toString()`
- `__toString()` **必须返回字符串**，否则会报致命错误

**注意事项**：

- `__toString()` 中**不能抛出异常**
- PHP 5 中 `__toString()` 必须是 public，且必须 return 字符串。
- 这是 POP 链中**出现频率最高**的桥梁之一。

### `__invoke()` 对象当函数调用

**触发条件**：把对象当作函数调用时触发，即 `$obj()`。

```php
<?php
class Callback {
    public $cmd = "phpinfo();";

    public function __invoke($arg = null) {
        echo "__invoke 被触发，参数: {$arg}\n";
        eval($this->cmd);
    }
}

$c = new Callback();
$c("test");       // 对象当函数用，触发 __invoke
?>
```

- `$c("test")` 触发 `__invoke()`，参数 `test` 传给 `$arg`
- 如果 `__invoke()` 里有 `eval($this->cmd)`，属性可控就是 RCE

**在 POP 链中的典型用法**：

```php
// 很多时候链条里会出现这种写法：
$function = $this->p;   // $this->p 是一个对象
return $function();     // 触发该对象的 __invoke()
```

**注意事项**： `__invoke()` 在 PHP 5.3+ 才支持。

### `__get()` / `__set()`

**`__get()` 触发条件**：读取**不存在**或**不可访问**（private/protected）的属性时触发。
**`__set()` 触发条件**：给**不存在**或**不可访问**的属性赋值时触发。

```php
<?php
class Magic {
    private $secret = "隐藏属性";
    public $data = array();

    // 读取不可访问或不存在的属性
    public function __get($name) {
        echo "__get 被触发，读取: {$name}\n";
        if ($name === "secret") {
            return $this->secret;
        }
        return null;
    }

    // 设置不可访问或不存在的属性
    public function __set($name, $value) {
        echo "__set 被触发，设置: {$name} = {$value}\n";
        $this->data[$name] = $value;
    }
}

$m = new Magic();
echo $m->secret, "\n";        // private 属性，类外访问 → __get
echo $m->notExist, "\n";      // 不存在的属性 → __get
$m->newProp = "hello";        // 不存在的属性赋值 → __set
$m->secret = "改写";          // private 属性赋值 → __set
print_r($m->data);
?>
```

**输出**：

```log
__get 被触发，读取: secret
隐藏属性
__get 被触发，读取: notExist

__set 被触发，设置: newProp = hello
__set 被触发，设置: secret = 改写
Array
(
    [newProp] => hello
    [secret] => 改写
)
```

**注意事项**：

- **访问不存在的属性**才会触发 `__get()`，访问存在的 public 属性不会触发
- **给不存在的属性赋值**才会触发 `__set()`

### `__isset()` / `__unset()`

**触发条件**：对不可访问/不存在的属性调用 `isset()`、`empty()`、`unset()` 时触发。

```php
<?php
class Magic {
    private $hidden = "value";
    public $data = array();

    public function __isset($name) {
        echo "__isset 被触发: {$name}\n";
        return isset($this->data[$name]);
    }

    public function __unset($name) {
        echo "__unset 被触发: {$name}\n";
        unset($this->data[$name]);
    }

    public function __set($name, $value) {
        $this->data[$name] = $value;
    }
}

$m = new Magic();
$m->foo = "bar";                 // __set
var_dump(isset($m->foo));        // 属性 foo 不存在于类中 → __isset
var_dump(empty($m->hidden));     // private → __isset
unset($m->foo);                  // __unset
?>
```

- `isset($m->foo)` 对不存在的属性检查，触发 `__isset()`
- `unset($m->foo)` 对不存在的属性销毁，触发 `__unset()`

**输出**：

```log
__isset 被触发: foo
bool(true)
__isset 被触发: hidden
bool(true)
__unset 被触发: foo

```

### `__call()` / `__callStatic()`

- **`__call()` 触发条件**：调用**不存在**或**不可访问**的实例方法时触发。
- **`__callStatic()` 触发条件**：静态调用不存在的方法时触发。

```php
<?php
class Magic {
    // 调用不存在的方法
    public function __call($name, $arguments) {
        echo "__call 被触发，方法名: {$name}\n";
        echo "参数: ";
        print_r($arguments);
        eval($this->cmd ?? "echo 'no cmd';");
    }

    // 静态调用不存在的方法
    public static function __callStatic($name, $arguments) {
        echo "__callStatic 被触发，方法名: {$name}\n";
    }
}

$m = new Magic();
$m->notExist("a", "b");       // 调用不存在的方法 → __call
Magic::staticNotExist();      // 静态调用不存在的方法 → __callStatic
?>
```

**输出**：

```log
__call 被触发，方法名: notExist
参数: Array
(
    [0] => a
    [1] => b
)
no cmd__callStatic 被触发，方法名: staticNotExist
```

**补充注意**：在 POP 链中，攻击者**不需要关心调用的方法名是什么**，只要代码里出现 `$obj->任意方法()`，且该方法不存在，就会触发 `__call()`

- `__callStatic()` 必须声明为 `static`，且是 PHP 5.3+ 支持。

### `__set_state()` / `__debugInfo()`

- **`__set_state()`**：用 `var_export()` 导出对象并重建时触发。
- **`__debugInfo()`**：用 `var_dump()` 打印对象时触发，可控制显示哪些属性。

```php
<?php
class Debug {
    public $public = "可见";
    private $secret = "隐藏";

    public static function __set_state($data) {
        echo "__set_state 被触发\n";
        $obj = new self();
        $obj->public = $data["public"];
        return $obj;
    }

    public function __debugInfo() {
        echo "__debugInfo 被触发\n";
        return ["public" => $this->public];   // 隐藏 secret
    }
}

$d = new Debug();
var_dump($d);                    // 触发 __debugInfo
$code = var_export($d, true);    // 生成可重建的代码
echo $code, "\n";
$d2 = eval("return $code;");     // 触发 __set_state
?>
```

- `var_dump($d)` 调用 `__debugInfo()`，只显示 `public` 属性
- `var_export()` + `eval()` 重建对象时调用 `__set_state()`

> **注意事项**：这两个方法在常规POP链中很少作为入口，但在某些"反序列化+信息泄露"场景下，`__debugInfo()` 可能泄露敏感属性。

### `__autoload()` 与 `spl_autoload_register()`

**触发条件**：使用一个尚未定义的类时，PHP 尝试自动加载它。

```php
<?php
// 老式自动加载（PHP 7.2 起废弃，PHP 8 移除）
function __autoload($className) {
    echo "__autoload 被触发，加载: {$className}\n";
    require_once "./classes/{$className}.php";
}

// 新式自动加载（推荐）
spl_autoload_register(function ($className) {
    echo "spl_autoload_register 被触发，加载: {$className}\n";
    $file = "./classes/{$className}.php";
    if (file_exists($file)) {
        require_once $file;
    }
});

$obj = new SomeClass();   // SomeClass 未定义 → 触发自动加载
?>
```

**7.2以下版本输出**：

```log
spl_autoload_register 被触发，加载: SomeClass
<br />
<b>Fatal error</b>:  Uncaught Error: Class 'SomeClass' not found in C:\phpstudy_pro\WWW\001.php:17
Stack trace:
#0 {main}
  thrown in <b>C:\phpstudy_pro\WWW\001.php</b> on line <b>17</b><br />
```

**7.2以上版本输出**：

```log
<br />
<b>Deprecated</b>:  __autoload() is deprecated, use spl_autoload_register() instead in <b>C:\phpstudy_pro\WWW\001.php</b> on line <b>3</b><br />
spl_autoload_register 被触发，加载: SomeClass
<br />
<b>Fatal error</b>:  Uncaught Error: Class 'SomeClass' not found in C:\phpstudy_pro\WWW\001.php:17
Stack trace:
#0 {main}
  thrown in <b>C:\phpstudy_pro\WWW\001.php</b> on line <b>17</b><br />
```

## 序列化

**作用**：把对象/数组等复杂数据结构，转换成**可存储、可传输的字符串**。

**主要用途**：

1. 把对象状态存入数据库、文件、Session
2. 跨页面、跨服务传输对象
3. 缓存

```php
<?php
class Test {
    public $flag;
    public $name = "lang";
    public $age = 10;
}

$test = new Test();
$test->flag = true;
$test->name = "xiaoming";
$test->age = 20;

echo serialize($test), "\n";
?>
```

**输出**：

```log
O:4:"Test":3:{s:4:"flag";b:1;s:4:"name";s:8:"xiaoming";s:3:"age";i:20;}
```

**逐字节拆解**：

```txt
O:4:"Test":3:{ ... }
│ │  │     │
│ │  │     └─ 属性数量：3 个
│ │  └─────── 类名："Test"（4 个字符）
│ └────────── 类名长度：4
└──────────── 类型标识：O = Object（对象）

s:4:"flag";b:1;
│ │   │     │ └─ 布尔值 true
│ │   │     └─── 类型标识 b = boolean
│ │   └───────── 属性名 "flag"
│ └───────────── 属性名长度 4
└─────────────── 类型标识 s = string

s:8:"xiaoming";   → 字符串属性，长度 8，值 "xiaoming"
i:20;             → 整数属性，值 20
```

**数组序列化示例**：

```php
<?php
$arr = ["name" => "admin", "age" => 20];
echo serialize($arr), "\n";
// a:2:{s:4:"name";s:5:"admin";s:3:"age";i:20;}
?>
```

**对象引用的序列化示例**：

```php
<?php
class A { public $x = 1; }
$a = new A();
$arr = [$a, $a];   // 同一个对象出现两次
echo serialize($arr), "\n";
// a:2:{i:0;O:1:"A":1:{s:1:"x";i:1;}i:1;r:2;}
// r:2 表示引用第 2 个位置的对象（即 i:0 的那个 A 对象）
?>
```

### 访问控制对序列化结果的影响

```php
<?php
class User {
    public    $pub = "public";
    protected $pro = "protected";
    private   $pri = "private";
}

$u = new User();
$s = serialize($u);
echo "原始: ", $s, "\n";
echo "URL编码: ", urlencode($s), "\n";

// 逐个字节看 protected 属性名的构成
$proName = "\0*\0pro";
echo "protected 属性名长度: ", strlen($proName), "\n";   // 6

$priName = "\0User\0pri";
echo "private 属性名长度: ", strlen($priName), "\n";     // 9
?>
```

**输出**：

```log
原始: O:4:"User":3:{s:3:"pub";s:6:"public";s:6:"*pro";s:9:"protected";s:9:"Userpri";s:7:"private";}
URL编码: O%3A4%3A%22User%22%3A3%3A%7Bs%3A3%3A%22pub%22%3Bs%3A6%3A%22public%22%3Bs%3A6%3A%22%00%2A%00pro%22%3Bs%3A9%3A%22protected%22%3Bs%3A9%3A%22%00User%00pri%22%3Bs%3A7%3A%22private%22%3B%7D
protected 属性名长度: 6
private 属性名长度: 9
```

**注意事项（必读）**：

1. **空字符必须算进长度**
2. 通过 URL GET 传参时，空字符要写成 `%00`，而 `serialize()` 输出里的 `\0` 是真实的 NUL 字节，直接复制可能丢失。

## 反序列化

**反序列化**：把序列化字符串重新解析成 PHP 对象/数组。

```php
<?php
class Test {
    public $flag;
    public $name = "lang";
    public $age = 10;
}

$serialized = 'O:4:"Test":3:{s:4:"flag";b:1;s:4:"name";s:5:"zhang";s:3:"age";i:20;}';
$obj = unserialize($serialized);
var_dump($obj);
?>
```

**输出**：

```log
object(Test)#1 (3) {
  ["flag"]=>
  bool(true)
  ["name"]=>
  string(5) "zhang"
  ["age"]=>
  int(20)
}
```

- `unserialize()` 根据字符串里的类名 `Test` 创建对象，并按里面的值恢复属性

### 反序列化流程

`unserialize()` 只做三件事：

1. **解析字符串结构**：读懂类型标识、类名、属性名和值
2. **创建对象并恢复属性**：根据类名实例化对象，把属性值直接写进去
3. **在特定时机触发魔术方法**：如 `__wakeup()`（反序列化后立即）、`__destruct()`（脚本结束时）

**关键点**：

- **不会调用 `__construct()`**
- **不会校验属性值**（直接写入）
- **不会执行普通方法**（只有魔术方法会被自动触发）

## 反序列化漏洞原理

**本质**：程序把**用户可控的序列化数据**传给 `unserialize()`，且没有充分验证，导致攻击者能控制对象属性，并通过魔术方法或方法调用链触发危险操作。

**三个产生条件**：

1. 存在 `unserialize()` 且参数用户可控（如 `$_GET`、`$_POST`、Cookie、文件内容）
2. 类中存在"可被利用的魔术方法或方法调用链"
3. 链条中存在危险函数（`eval`、`system`、`include`、`file_get_contents` 等）

**常见危险函数清单**：

```php
// 代码执行
eval(), assert(), preg_replace(/e), create_function(), call_user_func(), call_user_func_array()

// 命令执行
system(), exec(), passthru(), shell_exec(), popen(), proc_open(), `反引号`

// 文件操作
file_get_contents(), file_put_contents(), include(), require(), include_once(), readfile(), unlink(), fopen()

// 其他
__call, __invoke 中的动态调用
```

### 最简单利用例子：`__destruct` + `eval`

```php
<?php
class Example {
    public $code = '';

    public function __destruct() {
        eval($this->code);     // 危险函数 + 可控属性
    }
}

$data = $_GET['data'];
unserialize($data);
?>
```

- `Example` 类的 `__destruct()` 里执行 `eval($this->code)`
- `$code` 是 public 属性，可以通过序列化字符串完全控制
- 脚本结束时 `__destruct()` 自动触发 → 无需手动调用任何方法

**生成 payload 的 EXP（`exp.php`）**：

```php
<?php
class Example {
    public $code = '';
}

$obj = new Example();
$obj->code = 'phpinfo();';
echo serialize($obj), "\n";
?>
```

**操作流程**：

1. 运行 `exp.php` 得到 payload
2. 访问：`http://target/vuln.php?data=O:7:"Example":1:{s:4:"code";s:10:"phpinfo();";}`
3. 脚本结束时 `unserialize()` 创建的对象被销毁，触发 `__destruct()`
4. 执行 `eval('phpinfo();')`，输出 phpinfo 页面

## POP链

<!-- 待补充 -->
