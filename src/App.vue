<script setup>
  import { ref, computed, watch } from "vue";
  import Header from "./components/Header.vue";
  import Button from "./components/Button.vue";
  import { calcularTotalPagar } from "./helpers";

  const cantidad = ref(10000);
  const plazo = ref(6);
  const total = ref(0);

  const MIN = 0;
  const MAX = 20000;
  const STEP = 100;

  const formatearDinero = (valor) => {
    const formatter = new Intl.NumberFormat("en-US", {
      style: "currency",
      currency: "USD",
      maximumFractionDigits: 0,
    });
    return formatter.format(valor);
  };

  watch([cantidad, plazo], () => {
    total.value = calcularTotalPagar(cantidad.value, plazo.value);
  }, { immediate: true });

  const pagoMensual = computed(() => {
    return total.value / plazo.value;
  });

  const handleClickDecremento = () => {
    const valor = cantidad.value - STEP;
    if (valor < MIN) return;
    cantidad.value = valor;
  };

  const handleClickIncremento = () => {
    const valor = cantidad.value + STEP;
    if (valor > MAX) return;
    cantidad.value = valor;
  };
</script>

<template>
  <div class="my-20 max-w-lg mx-auto bg-white p-10 shadow">
    <Header />

    <div className="flex justify-between mb-6">
      <Button 
        :operador="'-'"
        @fn="handleClickDecremento" 
      ></Button>
      <Button 
        :operador="'+'"
        @fn="handleClickIncremento"
      ></Button>
    </div>

    <input
      type="range"
      class="w-full h-6 bg-gray-200 accent-lime-500 hover:accent-lime-600"
      @input="handleChange"
      :min="MIN"
      :max="MAX"
      :step="STEP"
      v-model.number="cantidad"
    />

    <p class="text-center my-10 text-5xl font-extrabold text-indigo-600">
      {{ formatearDinero(cantidad) }}
    </p>

    <h2 class="text-2xl font-extrabold text-gray-500 text-center">
      Elige un <span class="text-indigo-600">Plazo </span>a pagar
    </h2>

    <select 
      class="mt-5 w-full p-2 bg-white border border-gray-300 rounded-lg text-center text-xl font-bold text-gray-500"
      v-model.number="plazo"
    >
      <option value="6">6 meses</option>
      <option value="12">12 meses</option>
      <option value="24">24 meses</option>
    </select>

    <div v-if="total > 0" class="my-5 space-y-3 bg-gray-50 p-5">
      <h2 class="text-2xl font-extrabold text-gray-500 text-center">
        Resumen <span class="text-indigo-600">de pagos </span>
      </h2>

      <p class="text-xl text-gray-500 text-center font-bold">
        {{plazo}} Meses
      </p>

      <p class="text-xl text-gray-500 text-center font-bold">
        Total a pagar {{ formatearDinero(total) }}
      </p>

      <p class="text-xl text-gray-500 text-center font-bold">
        Mensuales: {{ formatearDinero(pagoMensual) }}
      </p>
    </div>

    <p v-else class="text-center my-5">
      Elige un plazo y una cantidad para pagar
    </p>
  </div>
</template>
