<script lang="ts">
    let { monto }: { monto: number } = $props();

    let tasaDolar = $state<number | null>(null);
    let loading = $state(true);
    let error = $state("");

    let total = $derived(
        tasaDolar === null ? null : tasaDolar * (monto ?? 0),
    );

    const formattedAmount = (amount: number) => amount.toFixed(2);

    $effect(() => {
        const controller = new AbortController();

        async function loadExchangeRate() {
            try {
                const response = await fetch("/data/exchangeRate.json", {
                    signal: controller.signal,
                });
                if (!response.ok) {
                    throw new Error(`HTTP error: ${response.status}`);
                }
                const data = await response.json();
                tasaDolar = data.tasa;
            } catch (err) {
                if (err instanceof Error && err.name !== "AbortError") {
                    error = "Tasa no disponible.";
                }
            } finally {
                loading = false;
            }
        }

        loadExchangeRate();
        return () => controller.abort();
    });
</script>

{#if loading}
    <span class="text-sm text-muted">Calculando...</span>
{:else if error}
    <span class="text-sm font-medium text-red-700">{error}</span>
{:else if total !== null}
    <span class="font-bold text-brand">{formattedAmount(total)} Bs</span>
{:else}
    <span class="text-sm text-muted">Cambio no disponible.</span>
{/if}
