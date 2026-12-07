# SkinsMoney PHP SDK

PHP client for the [SkinsMoney](https://skinsmoney.gg) API. Use it to accept CS2 skins as payment on your site and to buy CS2 skins from your partner balance, delivered to any Steam Trade URL.

- API reference: https://doc.skinsmoney.gg
- Deposit API guide: https://skinsmoney.gg/en/cs2-skin-deposit-api
- Buy API guide: https://skinsmoney.gg/en/cs2-skin-buy-api
- Integration guide: https://skinsmoney.gg/en/integration

Requires PHP 8.0 or newer.

## Installation

```
composer require skinsmoney/skinsmoney
```

## Before you start

1. [Create a partner account](https://skinsmoney.gg/en/partner/auth/register) and add a service in the panel.
2. Copy the service UUID from the service page.
3. Generate an API token in the panel. Every request sends it as `Authorization: Bearer <token>`.

The examples below use `YOUR_API_TOKEN` and `SERVICE_UUID` for these two values.

## Accept a skin deposit

Create a deposit, then redirect the user to the returned URL. They pick skins from their Steam inventory and accept the trade offer on our page.

```php
use SkinsMoney\SkinsMoney;
use SkinsMoney\Exceptions\ValidationException;

$skinsMoney = new SkinsMoney('YOUR_API_TOKEN');

try {
    $payment = $skinsMoney->service('SERVICE_UUID')
        ->createDeposit()
        ->setMinValue(10.00)
        ->setCurrencyCode('USD')
        ->setCustom('order-1842')
        ->setRedirectUrl('https://your-site.com/deposit/finished')
        ->make();

    header('Location: '.$payment->getRedirectUrl());
} catch (ValidationException $exception) {
    print_r($exception->getErrors());
}
```

`custom` comes back in the IPN and in the deposit details, so you can match the deposit to your order. Check the status later with:

```php
$deposit = $skinsMoney->service('SERVICE_UUID')->getDepositInfo('DEPOSIT_UUID');
```

## Buy a skin and send it to a Steam Trade URL

List the skins for sale, then buy one by its ID. `maxPrice` is in USD. If the current price is higher, the API refuses the purchase with `PRICE_EXCEEDS_MAX` and nothing is charged.

```php
$service = $skinsMoney->service('SERVICE_UUID');

$items = $service->getItemsForSale();

$buy = $service->buyItem()
    ->setItemId(123321)
    ->setMaxPrice(4.20)
    ->setTradeUrl('https://steamcommunity.com/tradeoffer/new/?partner=...&token=...')
    ->make();

$status = $service->getBuyStatus('BUY_UUID');
```

The buyer receives the trade offer from our bot. Status changes also arrive at your buy IPN URL.

## Supported currencies

```php
$currencies = $skinsMoney->currencies()->get();
```

## More examples

The [examples](examples) folder has one runnable script per call.

## Support

Questions about the API: https://skinsmoney.gg/en/contact

## License

MIT
