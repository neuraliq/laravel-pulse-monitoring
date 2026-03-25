# Pulse Production Configuration

## Redis Ingest (Recommended for Production)

```env
PULSE_INGEST_DRIVER=redis
PULSE_REDIS_CONNECTION=pulse
```

```php
// config/database.php
'redis' => [
    'pulse' => [
        'url' => env('REDIS_URL'),
        'host' => env('REDIS_HOST', '127.0.0.1'),
        'port' => env('REDIS_PORT', '6379'),
        'database' => env('PULSE_REDIS_DB', '3'),
    ],
],
```

## Sampling for High Traffic

```php
// config/pulse.php
'recorders' => [
    \Laravel\Pulse\Recorders\SlowRequests::class => [
        'enabled' => true,
        'sample_rate' => 0.1, // 10% sampling for > 1000 req/s
        'threshold' => 1000,
    ],
    \Laravel\Pulse\Recorders\UserRequests::class => [
        'enabled' => true,
        'sample_rate' => 0.1,
    ],
    \Laravel\Pulse\Recorders\CacheInteractions::class => [
        'enabled' => true,
        'sample_rate' => 0.01, // 1% — cache generates lots of data
        'ignore' => ['/^pulse:/', '/^laravel:/', '/^telescope:/'],
    ],
],
```

## Data Retention

```php
// Scheduled task
$schedule->command('pulse:purge --hours=168')->daily(); // Keep 7 days

// Or set globally
// config/pulse.php
'trim' => [
    'lottery' => [1, 1000], // 0.1% chance on each request
    'keep' => '7 days',
],
```

## Dashboard Access Control

```php
// Gate-based (recommended)
Gate::define('viewPulse', function (User $user) {
    return $user->hasRole('admin') || $user->email === 'admin@company.com';
});

// Or IP-based for staging
Gate::define('viewPulse', function (?User $user) {
    return in_array(request()->ip(), ['127.0.0.1', '10.0.0.1']);
});
```

## Separate Database (Optional)

For high-traffic apps, store Pulse data in a separate database:

```env
PULSE_DB_CONNECTION=pulse
```

```php
// config/database.php
'connections' => [
    'pulse' => [
        'driver' => 'mysql',
        'host' => env('PULSE_DB_HOST', '127.0.0.1'),
        'database' => env('PULSE_DB_DATABASE', 'pulse'),
        'username' => env('PULSE_DB_USERNAME'),
        'password' => env('PULSE_DB_PASSWORD'),
    ],
],
```
