<script>
    import { actions } from "astro:actions";
    import ConsultaDeuda from "./ConsultaDeuda.svelte";

    let cedula = $state("");
    let userData = $state(null);
    let error = $state("");
    let loading = $state(false);
    let selected = $state("V-");

    function handleErrorInCedula(ci) {
        if (!Number(ci)) {
            error = "Este campo solo debe contener números.";
            return false;
        }
        return true;
    }

    async function handleSubmit(event) {
        event.preventDefault();
        loading = true;
        userData = null;
        error = "";

        if (!handleErrorInCedula(cedula)) {
            loading = false;
            return;
        }

        const identity = selected + cedula;

        try {
            const result = await actions.getUserDebt({ cedula: identity });

            if (!result || result.error) {
                error = result?.error
                    ? `${result.error}`
                    : "Ocurrió un error inesperado al procesar la solicitud.";
                return;
            }

            const nombre = result.data.usuario.results[0].nombre;
            const facturas = result.data.facturas.facturas;

            userData = {
                nombre,
                deuda: facturas ?? [],
                userUrl: result.data.usuario.results[0].id_servicio,
            };
        } catch (err) {
            error = "No pudimos consultar tu deuda. Inténtalo de nuevo.";
        } finally {
            loading = false;
        }
    }
</script>

<form
    onsubmit={handleSubmit}
    class="surface-card w-full max-w-xl p-7 sm:p-10"
>
    <span
        class="eyebrow mx-auto flex w-fit border-cyan-light/30 bg-cyan-light/10 text-cyan-light"
    >
        Consulta de saldo
    </span>
    <h2 class="font-display mt-5 text-center text-2xl font-bold sm:text-3xl">
        ¿Tienes facturas pendientes?
    </h2>
    <p class="text-lead mt-3 text-center text-sm">
        Ingresa tu identificación para ver el detalle de tu deuda.
    </p>

    <div class="mt-8 space-y-5">
        <div>
            <label class="text-sm font-semibold text-ink" for="tipo-id">
                Tipo de identificación
            </label>
            <select
                id="tipo-id"
                bind:value={selected}
                class="mt-2 w-full rounded-xl border border-line bg-surface px-4 py-3 text-ink outline-none transition focus:border-brand"
                required
            >
                <option value="V-">V — Venezolano</option>
                <option value="E-">E — Extranjero</option>
                <option value="J-">J — Jurídico</option>
            </select>
        </div>

        <div>
            <label class="text-sm font-semibold text-ink" for="cedula">
                Cédula o RIF
            </label>
            <input
                id="cedula"
                class="mt-2 w-full rounded-xl border border-line bg-surface px-4 py-3 text-ink outline-none transition placeholder:text-muted focus:border-brand"
                type="text"
                inputmode="numeric"
                placeholder="12345678"
                bind:value={cedula}
                required
            />
        </div>

        {#if error}
            <p class="rounded-xl bg-red-50 px-4 py-3 text-sm font-medium text-red-700">
                {error}
            </p>
        {/if}

        <button type="submit" disabled={loading} class="btn btn-primary w-full">
            {loading ? "Consultando..." : "Consultar deuda"}
        </button>
    </div>
</form>

{#if userData}
    <div
        class="fixed inset-0 z-[60] flex items-center justify-center bg-ink/75 p-4 backdrop-blur-sm"
        role="dialog"
        aria-modal="true"
        aria-label="Resultado de la consulta"
    >
        <div class="surface-card w-full max-w-lg p-7 sm:p-9">
            <div class="flex items-start justify-between gap-4">
                <div>
                    <p class="text-xs font-bold uppercase tracking-[0.18em] text-brand">
                        Resultado
                    </p>
                    <h3 class="font-display mt-3 text-2xl font-bold">
                        ¡Hola, {userData.nombre}!
                    </h3>
                </div>
                <button
                    type="button"
                    class="flex h-10 w-10 shrink-0 items-center justify-center rounded-full border border-line text-muted transition-colors hover:bg-surface"
                    onclick={() => (userData = null)}
                    aria-label="Cerrar resultado"
                >
                    <svg
                        class="h-4 w-4"
                        viewBox="0 0 24 24"
                        fill="none"
                        stroke="currentColor"
                        stroke-width="2"
                        stroke-linecap="round"
                        aria-hidden="true"
                    >
                        <path d="M6 6l12 12M18 6 6 18"></path>
                    </svg>
                </button>
            </div>

            <div class="mt-6 border-y border-line py-6">
                <ConsultaDeuda debt={userData.deuda} />
            </div>

            <div class="mt-6 flex flex-col gap-3 sm:flex-row">
                <button
                    type="button"
                    class="btn btn-outline !border-line !text-ink hover:!bg-surface sm:flex-1"
                    onclick={() => (userData = null)}
                >
                    Cerrar
                </button>
                {#if userData.deuda.length > 0}
                    <a
                        href={`/portal-pago/${userData.userUrl}`}
                        class="btn btn-primary sm:flex-1"
                    >
                        Pagar ahora
                    </a>
                {/if}
            </div>
        </div>
    </div>
{/if}
