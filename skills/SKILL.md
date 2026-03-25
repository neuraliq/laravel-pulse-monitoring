---
name: laravel-pulse-monitoring
description: "Laravel Pulse real-time application monitoring — server health, slow queries, exceptions, queue performance, cache hit rates, and custom metrics. Use when setting up Pulse, creating custom cards/recorders, monitoring application performance, tracking slow queries, identifying N+1 queries, monitoring queue throughput, or building custom dashboards. Triggers on tasks involving Pulse installation, dashboard customization, recording custom metrics, server monitoring, or any production observability. Use PROACTIVELY whenever application monitoring, performance tracking, or Pulse is mentioned."
compatible_agents:
  - Claude Code
  - Cursor
  - Windsurf
  - Copilot
tags:
  - laravel
  - pulse
  - monitoring
  - performance
  - observability
  - metrics
  - dashboard
  - php
---

# Laravel Pulse

Real-time application performance monitoring built into Laravel. Pulse captures slow queries, exceptions, queue health, cache stats, and server metrics — viewable on a beautiful dashboard.

## Setup

```bash
composer require laravel/pulse
php artisan vendor:publish --provider="Laravel\Pulse\PulseServiceProvider"
php artisan migrate
```

### Dashboard Access

```php
// app/Providers/AppServiceProvider.php
use Laravel\Pulse\Facades\Pulse;

public function boot(): void
{
    Pulse::user(fn ($user) => [
        'name' => $user->name,
        'extra' => $user->email,
        'avatar' => $user->avatar_url,
    ]);
}

// routes/web.php
Route::get('/pulse', function () {
    // Gate authorization
})->middleware(['auth', 'can:viewPulse']);

// AuthServiceProvider
Gate::define('viewPulse', function (User $user) {
    return $user->is_admin;
});
```

## Dashboard Configuration

```php
// resources/views/vendor/pulse/dashboard.blade.php
<x-pulse>
    <livewire:pulse.servers cols="full" />

    <livewire:pulse.usage cols="4" rows="2" />
    <livewire:pulse.queues cols="4" />
    <livewire:pulse.cache cols="4" />

    <livewire:pulse.slow-queries cols="8" />
    <livewire:pulse.exceptions cols="4" />

    <livewire:pulse.slow-requests cols="6" />
    <livewire:pulse.slow-jobs cols="6" />

    <livewire:pulse.slow-outgoing-requests cols="6" />
</x-pulse>
```

## Configuration (`config/pulse.php`)

```php
return [
    'path' => 'pulse',
    'storage' => ['driver' => env('PULSE_STORAGE_DRIVER', 'database')],

    'ingest' => ['driver' => env('PULSE_INGEST_DRIVER', 'storage')],

    'recorders' => [
        \Laravel\Pulse\Recorders\CacheInteractions::class => [
            'enabled' => true,
            'sample_rate' => 1, // 100% sampling
            'ignore' => ['/^pulse:/', '/^laravel:/'],
        ],
        \Laravel\Pulse\Recorders\Exceptions::class => [
            'enabled' => true,
            'sample_rate' => 1,
            'location' => true, // Include file:line
        ],
        \Laravel\Pulse\Recorders\Queues::class => [
            'enabled' => true,
            'sample_rate' => 1,
        ],
        \Laravel\Pulse\Recorders\Servers::class => [
            'enabled' => true,
            'directories' => ['/', '/home'],
        ],
        \Laravel\Pulse\Recorders\SlowJobs::class => [
            'enabled' => true,
            'threshold' => 1000, // ms
        ],
        \Laravel\Pulse\Recorders\SlowOutgoingRequests::class => [
            'enabled' => true,
            'threshold' => 1000,
        ],
        \Laravel\Pulse\Recorders\SlowQueries::class => [
            'enabled' => true,
            'threshold' => 300, // ms
            'location' => true,
        ],
        \Laravel\Pulse\Recorders\SlowRequests::class => [
            'enabled' => true,
            'threshold' => 1000,
        ],
        \Laravel\Pulse\Recorders\UserRequests::class => [
            'enabled' => true,
            'sample_rate' => 1,
        ],
    ],
];
```

## Custom Recorders

```php
namespace App\Pulse\Recorders;

use Laravel\Pulse\Facades\Pulse;
use Illuminate\Support\Facades\Event;

class PaymentRecorder
{
    public function register(): void
    {
        Event::listen(\App\Events\PaymentProcessed::class, function ($event) {
            Pulse::record('payment', $event->gateway, $event->amount)
                ->avg()
                ->count();
        });
    }
}
```

## Scheduled Cleanup

```php
// app/Console/Kernel.php
$schedule->command('pulse:check')->everyFiveSeconds();
$schedule->command('pulse:purge')->daily();
```

## Key Rules

1. Always run `pulse:check` on a schedule — it powers the server metrics card
2. Always set appropriate thresholds — 300ms for queries, 1000ms for requests
3. Always filter out Pulse's own cache keys — `'/^pulse:/'` in ignore patterns
4. Always use `sample_rate` in high-traffic apps — 0.1 (10%) for > 1000 req/s
5. Always prune old data — `pulse:purge` daily prevents database bloat
6. Always gate the dashboard — never expose Pulse publicly
7. Use custom recorders for business metrics — payments, signups, API calls
8. Use Redis ingest driver in production — `PULSE_INGEST_DRIVER=redis` reduces DB writes
9. Set `location: true` on slow queries — shows exact file:line causing the query
10. Monitor the Pulse database table size — trim retention period if it grows too large
