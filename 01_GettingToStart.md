# install

PHP 8.1以上が必要です。

```bash
composer require usuyuki/waka-chain
```

# start

```php
use Usuyuki/WakaChain/GenerateRandomWakaChain;
```

```php
class Hoge
{
    public function hoge()
    {
        $waka = new GenerateRandomWakaChain();
        echo $waka->FromOgura100()->generateInJaCC('-');
        //日本語の小倉百人一首をランダムに1つ選んで57577の順に区切りを-でつける
        echo $waka->FromOgura100()->generatedInJaKana('_');
        //日本語ひらがなの小倉百人一首をランダムに1つ選んで57577の順に区切りを_でつける
    }
}
```