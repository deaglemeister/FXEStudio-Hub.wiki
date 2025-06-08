# Криптографически безопасные функции случайных чисел в PHP 7.0.0

В PHP 7.0.0 добавлены новые функции для генерации криптографически безопасных псевдослучайных значений. Эти функции предназначены для использования в ситуациях, когда требуется высокая степень непредсказуемости, например, для генерации паролей, токенов, ключей шифрования и т.д.

## Реализованные функции

### random_bytes()

Функция `random_bytes()` генерирует криптографически безопасные псевдослучайные байты.

**Синтаксис:**
```php
string random_bytes(int $length)
```

**Параметры:**
- `$length` - Количество случайных байтов, которые нужно сгенерировать.

**Возвращаемое значение:**
- Строка, содержащая генерированные случайные байты.

**Исключения:**
- Выбрасывает исключение, если значение `$length` меньше 1.

### random_int()

Функция `random_int()` генерирует криптографически безопасные псевдослучайные целые числа в заданном диапазоне.

**Синтаксис:**
```php
int random_int(int $min, int $max)
```

**Параметры:**
- `$min` - Наименьшее значение, которое может быть возвращено (должно быть PHP_INT_MIN или больше).
- `$max` - Наибольшее значение, которое может быть возвращено (должно быть меньше или равно PHP_INT_MAX).

**Возвращаемое значение:**
- Криптографически безопасное случайное целое число в диапазоне от `$min` до `$max` включительно.

**Исключения:**
- Выбрасывает исключение, если `$min` больше `$max`.

## Примеры использования

### Примеры для random_bytes()

```php
<?php
// Получение 16 случайных байтов (например, для ключа шифрования)
$bytes = random_bytes(16);
var_dump(bin2hex($bytes)); // Выводит шестнадцатеричное представление байтов

// Генерация случайного токена для веб-приложения
$token = bin2hex(random_bytes(32));
var_dump($token);

// Создание случайного идентификатора
$id = bin2hex(random_bytes(8));
var_dump($id);
```

### Примеры для random_int()

```php
<?php
// Генерация случайного числа от 1 до 10
$number = random_int(1, 10);
var_dump($number);

// Генерация случайного числа для ID
$id = random_int(1000000, 9999999);
var_dump($id);

// Случайное число в большом диапазоне
$lottery = random_int(1, PHP_INT_MAX);
var_dump($lottery);

// Имитация броска кубика
$dice = random_int(1, 6);
var_dump("Выпало: $dice");
```

## Практические сценарии использования

### Генерация безопасного пароля

```php
<?php
function generateSecurePassword($length = 12) {
    $bytes = random_bytes($length);
    // Преобразуем в base64 и удаляем небезопасные символы
    $password = substr(str_replace(['+', '/', '='], ['', '', ''], base64_encode($bytes)), 0, $length);
    return $password;
}

var_dump(generateSecurePassword()); // Пароль длиной 12 символов
var_dump(generateSecurePassword(16)); // Пароль длиной 16 символов
```

### Создание CSRF-токена для форм

```php
<?php
function generateCSRFToken() {
    return bin2hex(random_bytes(32));
}

$token = generateCSRFToken();
var_dump("<input type='hidden' name='csrf_token' value='$token'>");

// Проверка токена
function validateCSRFToken($token) {
    return hash_equals($_SESSION['csrf_token'], $token);
}
```

### Генерация уникальных идентификаторов

```php
<?php
function generateUUID() {
    $data = random_bytes(16);
    $data[6] = chr(ord($data[6]) & 0x0f | 0x40);
    $data[8] = chr(ord($data[8]) & 0x3f | 0x80);
    
    return vsprintf('%s%s-%s-%s-%s-%s%s%s', str_split(bin2hex($data), 4));
}

var_dump(generateUUID()); // Например: "9f57c106-c21a-47a7-b5c0-b89638b7b29a"
```

## Использование в GUI-приложениях на JPHP

### Пример использования в классе формы

```php
<?php
namespace app\forms;

use std, gui, framework, app;
use php\gui\UXDialog; 

class MainForm extends AbstractForm
{
    /**
     * Генерирует криптографически безопасный CSRF-токен
     * @return string CSRF-токен в шестнадцатеричном формате
     */
    public function generateCSRFToken() 
    {
        return bin2hex(random_bytes(32));
    }
    
    /**
     * Обработчик нажатия кнопки
     */
    public function doButtonAction() 
    {
        $token = $this->generateCSRFToken();
        UXDialog::show("CSRF Token сгенерирован: $token", 'ИНФОРМАЦИЯ');
        
        // Сгенерировать пароль
        $password = $this->generateSecurePassword(16);
        UXDialog::show("Сгенерированный пароль: $password", 'ИНФОРМАЦИЯ');
        
        // Сгенерировать случайное число
        $randomNumber = $this->getRandomNumber(1, 1000);
        UXDialog::show("Случайное число от 1 до 1000: $randomNumber", 'ИНФОРМАЦИЯ');
    }
    
    /**
     * Генерирует случайный пароль
     * @param int $length Длина пароля
     * @return string Случайный пароль
     */
    public function generateSecurePassword($length = 12) 
    {
        $bytes = random_bytes($length);
        // Преобразуем в base64 и удаляем небезопасные символы
        return substr(str_replace(['+', '/', '='], ['', '', ''], base64_encode($bytes)), 0, $length);
    }
    
    /**
     * Генерирует случайное число в заданном диапазоне
     * @param int $min Минимальное значение
     * @param int $max Максимальное значение
     * @return int Случайное число
     */
    public function getRandomNumber($min = 1, $max = 100) 
    {
        return random_int($min, $max);
    }
}
```

### Важное замечание для GUI-приложений

При использовании функций `random_bytes()` и `random_int()` в GUI-приложениях, особенно в обработчиках событий, **необходимо помнить**, что:

1. Функции нужно определять как методы класса, а не как глобальные функции, чтобы избежать ошибки "Cannot redeclare function" при повторной загрузке формы.

2. Вызывать эти методы через `$this`, например:
   ```php
   // Правильно:
   $token = $this->generateCSRFToken();
   
   // Неправильно (вызовет ошибку при повторной загрузке формы):
   function generateCSRFToken() { ... }
   $token = generateCSRFToken();
   ```

3. Если функция используется в нескольких формах, лучше вынести её в отдельный класс-утилиту, например:
   ```php
   <?php
   namespace app\utils;
   
   class SecurityUtils {
       public static function generateToken() {
           return bin2hex(random_bytes(32));
       }
       
       public static function generatePassword($length = 12) {
           // реализация
       }
   }
   ```
   
   И использовать так:
   ```php
   use app\utils\SecurityUtils;
   
   // ...
   $token = SecurityUtils::generateToken();
   ```

## Преимущества использования

1. **Безопасность** - функции используют криптографически стойкие генераторы случайных чисел.
2. **Стандартизация** - единый интерфейс для всех платформ.
3. **Простота использования** - не требует внешних библиотек или сложной настройки.

## Технические детали реализации

В JPHP эти функции реализованы с использованием класса `java.security.SecureRandom`, который обеспечивает криптографически безопасные псевдослучайные числа на уровне Java. 