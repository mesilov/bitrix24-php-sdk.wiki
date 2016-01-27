## Example ##
### Init Bitrix24 object ###
``` php
	use Monolog\Logger;
	use Monolog\Handler\StreamHandler;

	// create a log channel
	$log = new Logger('bitrix24');
	$log->pushHandler(new StreamHandler('path/to/your.log', Logger::DEBUG));

	// init lib
	$obB24App = new \Bitrix24\Bitrix24(false, $log);
	$obB24App->setApplicationScope($arParams['B24_APPLICATION_SCOPE']);
	$obB24App->setApplicationId($arParams['B24_APPLICATION_ID']);
	$obB24App->setApplicationSecret($arParams['B24_APPLICATION_SECRET']);

	// set user-specific settings
	$obB24App->setDomain($arParams['DOMAIN']);
	$obB24App->setMemberId($arParams['MEMBER_ID']);
	$obB24App->setAccessToken($arParams['AUTH_ID']);
	$obB24App->setRefreshToken($arParams['REFRESH_ID']);
```

### Send im notification with attach from personal account and application ###
``` php
	$obAttach = new \Bitrix24\Im\Attach\Attach(null, \Bitrix24\Im\Attach\iAttach::STATUS_NORMAL);
	$obAttach->add(
		new \Bitrix24\Im\Attach\Item\File(
			'https://cp.bitrix.ru/upload/resize_cache/main/765/58_58_2/shelenkov.png',
			'Shelenkov Evgen documents',
			34567
		)
	);
	$obNotify = new \Bitrix24\Im\Notify($obB24App);
	$obNotify->addPersonal(1, 'Rich notification from personal account', '', '', $obAttach);
	$obNotify->addSystem(1, 'Rich notification from application', '', '', $obAttach);
```
![IM notification with attach from personal account and application](https://b24.io/upload/github-bitrix24-php-sdk-wiki/bitrix24-php-sdk-examp_im_1.png)
### Send im notification with user from personal account and application ###
``` php
	$obAttach = new Bitrix24\Im\Attach\Attach(null, Bitrix24\Im\Attach\iAttach::STATUS_NORMAL);
	$obAttach->add(
		new Bitrix24\Im\Attach\Item\User(
			'Shelenkov Evgen documents',
			'https://cp.bitrix.ru/upload/resize_cache/main/765/58_58_2/shelenkov.png',
			'https://cp.bitrix.ru/company/personal/user/274/'
		)
	);
	$obNotify = new \Bitrix24\Im\Notify($obB24App);
	$obNotify->addPersonal(1, 'Rich notification from personal account', '', '', $obAttach);
	$obNotify->addSystem(1, 'Rich notification from application', '', '', $obAttach);
```
![Send im notification with user from personal account and application](https://b24.io/upload/github-bitrix24-php-sdk-wiki/bitrix24-php-sdk-examp_im_user.png)
