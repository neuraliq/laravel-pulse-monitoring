# Custom Pulse Cards & Recorders

## Custom Recorder

```php
namespace App\Pulse\Recorders;

use App\Events\PaymentProcessed;
use App\Events\UserRegistered;
use Laravel\Pulse\Facades\Pulse;

class BusinessMetricsRecorder
{
    public array $listen = [
        PaymentProcessed::class,
        UserRegistered::class,
    ];

    public function record(PaymentProcessed|UserRegistered $event): void
    {
        match (true) {
            $event instanceof PaymentProcessed => Pulse::record(
                type: 'payment',
                key: $event->gateway,
                value: $event->amount,
            )->avg()->count(),

            $event instanceof UserRegistered => Pulse::record(
                type: 'registration',
                key: $event->source ?? 'organic',
            )->count(),
        };
    }
}
```

## Register Recorder

```php
// config/pulse.php
'recorders' => [
    // ... built-in recorders
    \App\Pulse\Recorders\BusinessMetricsRecorder::class => [
        'enabled' => true,
    ],
],
```

## Custom Card (Livewire Component)

```php
namespace App\Livewire\Pulse;

use Laravel\Pulse\Livewire\Card;
use Livewire\Attributes\Lazy;

#[Lazy]
class PaymentMetrics extends Card
{
    public function render()
    {
        [$payments, $time, $runAt] = $this->remember(fn () => [
            Pulse::aggregate('payment', 'count', $this->periodAsInterval()),
            Pulse::aggregate('payment', 'avg', $this->periodAsInterval()),
        ]);

        return view('livewire.pulse.payment-metrics', [
            'payments' => $payments,
            'time' => $time,
            'runAt' => $runAt,
        ]);
    }
}
```

## Card Blade View

```blade
{{-- resources/views/livewire/pulse/payment-metrics.blade.php --}}
<x-pulse::card :cols="$cols" :rows="$rows" :class="$class">
    <x-pulse::card-header name="Payment Metrics">
        <x-slot:icon>
            <x-pulse::icons.currency-dollar />
        </x-slot:icon>
    </x-pulse::card-header>

    <x-pulse::scroll :expand="$expand">
        <div class="grid grid-cols-2 gap-4 p-4">
            @foreach ($payments as $payment)
                <div>
                    <span class="text-sm text-gray-500">{{ $payment->key }}</span>
                    <p class="text-xl font-bold">{{ number_format($payment->count) }}</p>
                </div>
            @endforeach
        </div>
    </x-pulse::scroll>
</x-pulse::card>
```

## Add to Dashboard

```blade
{{-- resources/views/vendor/pulse/dashboard.blade.php --}}
<x-pulse>
    <livewire:pulse.servers cols="full" />
    <livewire:pulse.payment-metrics cols="4" />
    {{-- ... other cards --}}
</x-pulse>
```
