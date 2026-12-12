<p align="center">
    <a href="https://github.com/yiisoft" target="_blank">
        <img src="https://yiisoft.github.io/docs/images/yii_logo.svg" height="100px" alt="Yii">
    </a>
    <h1 align="center">Yii Application Runner</h1>
    <br>
</p>

[![Latest Stable Version](https://poser.pugx.org/yiisoft/yii-runner/v/stable.png)](https://packagist.org/packages/yiisoft/yii-runner)
[![Total Downloads](https://poser.pugx.org/yiisoft/yii-runner/downloads.png)](https://packagist.org/packages/yiisoft/yii-runner)
[![Build status](https://github.com/yiisoft/yii-runner/workflows/build/badge.svg)](https://github.com/yiisoft/yii-runner/actions?query=workflow%3Abuild)
[![Code Coverage](https://codecov.io/gh/yiisoft/yii-runner/branch/master/graph/badge.svg)](https://codecov.io/gh/yiisoft/yii-runner)
[![Mutation testing badge](https://img.shields.io/endpoint?style=flat&url=https%3A%2F%2Fbadge-api.stryker-mutator.io%2Fgithub.com%2Fyiisoft%2Fyii-runner%2Fmaster)](https://dashboard.stryker-mutator.io/reports/github.com/yiisoft/yii-runner/master)
[![static analysis](https://github.com/yiisoft/yii-runner/workflows/static%20analysis/badge.svg)](https://github.com/yiisoft/yii-runner/actions?query=workflow%3A%22static+analysis%22)
[![type-coverage](https://shepherd.dev/github/yiisoft/yii-runner/coverage.svg)](https://shepherd.dev/github/yiisoft/yii-runner)

The package defines Yii Application Runner. A runner hides application initialization details making configuration
process easier.

## Requirements

- PHP 8.0 - 8.5.

## Installation

The package could be installed with [Composer](https://getcomposer.org):

```shell
composer require yiisoft/yii-runner
```

## General usage

Install one of the adapters:

- [Console](https://github.com/yiisoft/yii-runner-console)
- [HTTP](https://github.com/yiisoft/yii-runner-http)
- [FrankenPHP](https://github.com/yiisoft/yii-runner-frankenphp)
- [Rapira](https://github.com/yiisoft/yii-runner-rapira)
- [RoadRunner](https://github.com/yiisoft/yii-runner-roadrunner)
- [Swoole](https://github.com/yiisoft/yii-runner-swoole)

Instantiate and run it in an entry script:

```php
use Yiisoft\Yii\Runner\Http\HttpApplicationRunner;

require_once __DIR__ . '/autoload.php';

(new HttpApplicationRunner(
    rootPath: __DIR__, 
    debug: $_ENV['YII_DEBUG'],
    environment: $_ENV['YII_ENV']
))->run();
```

## Configuration

To configure your application, follow the [Yii configuration guide](https://yiisoft.github.io/docs/guide/concept/configuration.html).
It explains where to put configuration files, register services, and set application parameters.

Choose the configuration environment with the runner's `environment` constructor argument, as shown in the entry
script above. For example, use `dev` or `prod` if you have defined those environments in your application.
See [Yii Config environments](https://github.com/yiisoft/config#environments) for how to define them.

For an HTTP application, configure services in these groups:

- `di-web`: define services and their dependencies.
- `di-providers-web`: register service providers.
- `di-delegates-web`: register additional containers to look up services in.
- `di-tags-web`: assign tags to services.

See [Yii DI](https://github.com/yiisoft/di) for configuring services, providers, delegates, and tags, and
[Yii Definitions](https://github.com/yiisoft/definitions) for supported service definition formats.
If your application uses different group names, pass them through the runner's `diGroup`, `diProvidersGroup`,
`diDelegatesGroup`, and `diTagsGroup` constructor arguments. See [Yii Config groups](https://github.com/yiisoft/config#config-groups)
for how to map group names to configuration files.

To use an existing configuration instance, assign `$runner = $runner->withConfig($config)` before calling `run()`.
To use your own PSR-11 container, assign `$runner = $runner->withContainer($container)` before calling `run()`.
Both methods return a new runner instance, so use the returned value for subsequent calls.

## Documentation

- [Internals](docs/internals.md)

If you need help or have a question, the [Yii Forum](https://forum.yiiframework.com/c/yii-3-0/63) is a good place for that.
You may also check out other [Yii Community Resources](https://www.yiiframework.com/community).

## License

The Yii Application Runner is free software. It is released under the terms of the BSD License.
Please see [`LICENSE`](./LICENSE.md) for more information.

Maintained by [Yii Software](https://www.yiiframework.com/).

## Support the project

[![Open Collective](https://img.shields.io/badge/Open%20Collective-sponsor-7eadf1?logo=open%20collective&logoColor=7eadf1&labelColor=555555)](https://opencollective.com/yiisoft)

## Follow updates

[![Official website](https://img.shields.io/badge/Powered_by-Yii_Framework-green.svg?style=flat)](https://www.yiiframework.com/)
[![Twitter](https://img.shields.io/badge/twitter-follow-1DA1F2?logo=twitter&logoColor=1DA1F2&labelColor=555555?style=flat)](https://twitter.com/yiiframework)
[![Telegram](https://img.shields.io/badge/telegram-join-1DA1F2?style=flat&logo=telegram)](https://t.me/yii3en)
[![Facebook](https://img.shields.io/badge/facebook-join-1DA1F2?style=flat&logo=facebook&logoColor=ffffff)](https://www.facebook.com/groups/yiitalk)
[![Slack](https://img.shields.io/badge/slack-join-1DA1F2?style=flat&logo=slack)](https://yiiframework.com/go/slack)
