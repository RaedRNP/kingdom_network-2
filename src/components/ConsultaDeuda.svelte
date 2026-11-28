<script lang="ts">
    import add from "../utils/common/sumListNumbers";

    interface FacturaData {
        fecha_emision: string;
        fecha_vencimiento: string;
        total: number;
    }

    let { debt }: { debt: FacturaData[] } = $props();

    let tasaDolar = $state<number | null>(null);
    let loading = $state(true);
    let error = $state("");

    let montos = $derived(debt.map((factura) => factura.total));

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
                    error = "No pudimos cargar la tasa de cambio.";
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
    <p class="text-sm text-muted">Calculando el total al cambio...</p>
{:else if error}
    <p class="text-sm font-medium text-red-700">{error}</p>
{:else if tasaDolar !== null}
    {#if montos.length < 1}
        <p class="text-center text-sm font-medium text-muted">
            No tienes facturas vencidas. ¡Gracias por estar al día!
        </p>
    {:else}
        <div class="text-center">
            <p class="text-sm text-muted">Facturas vencidas: {montos.length}</p>
            <p class="mt-2 text-sm font-medium text-ink">Monto a pagar</p>
            <p class="font-display mt-1 text-3xl font-bold text-brand">
                {formattedAmount(tasaDolar * montos.reduce(add, 0))} Bs
            </p>
        </div>
    {/if}
{:else}
    <p class="text-sm text-muted">Tasa de cambio no disponible.</p>
{/if}
