```php
/**
 * \Exception
 * 		\Bitrix24Exception — base class
 * 			\Bitrix24IoException — I/O network errors
 * 			    \Bitrix24EmptyResponseException — empty response from Bitrix24 portal
 * 			\Bitrix24ApiException — API level errors
 * 				\Bitrix24WrongClientException — Wrong client or application will be deleted from portal
 * 				\Bitrix24MethodNotFoundException — API-method not found
 * 				\Bitrix24TokenIsInvalidException — The access token provided is invalid
 * 				\Bitrix24TokenIsExpiredException — The access token provided has expired
 * 				\Bitrix24PortalDeletedException — Bitrix24 portal deleted
 * 				\Bitrix24PaymentRequiredException — Bitrix24 application payment required
 * 			\Bitrix24SecurityException — Security errors for protected methods
 */
``` 