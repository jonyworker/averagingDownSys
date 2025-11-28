<template>
  <div
    class="w-full max-w-xl p-6 rounded-2xl shadow-lg bg-white/80 dark:bg-zinc-800"
  >
    <h1 class="text-2xl font-bold text-center mb-4">📉 股票攤平計算機</h1>

    <!-- Tabs -->
    <div class="flex justify-center gap-3 mb-4">
      <button
        class="px-4 py-2 rounded-lg font-bold transition bg-blue-600 text-white shadow disabled:opacity-40"
        :disabled="tab === 'avg'"
        @click="tab = 'avg'"
      >
        計算需要買幾張
      </button>

      <button
        class="px-4 py-2 rounded-lg font-bold transition
               bg-zinc-300 text-zinc-900 dark:bg-zinc-600 dark:text-white
               disabled:opacity-40"
        :disabled="tab === 'reverse'"
        @click="tab = 'reverse'"
      >
        買 X 張 → 均價變多少
      </button>
    </div>

    <!-- Input fields -->
    <div class="grid grid-cols-2 gap-4 mb-4">
      <div>
        <label class="font-medium">現有張數</label>
        <input v-model.number="currentShares" type="number"
               class="w-full mt-1 p-2 rounded border bg-zinc-100 dark:bg-zinc-700 dark:border-zinc-600" />
      </div>

      <div>
        <label class="font-medium">目前均價</label>
        <input v-model.number="currentAvg" type="number"
               class="w-full mt-1 p-2 rounded border bg-zinc-100 dark:bg-zinc-700 dark:border-zinc-600" />
      </div>

      <div>
        <label class="font-medium">現價</label>
        <input v-model.number="marketPrice" type="number"
               class="w-full mt-1 p-2 rounded border bg-zinc-100 dark:bg-zinc-700 dark:border-zinc-600" />
      </div>

      <!-- 攤平目標均價 -->
      <div v-if="tab === 'avg'">
        <label class="font-medium">希望壓到的均價</label>
        <input v-model.number="targetAvg" type="number"
               class="w-full mt-1 p-2 rounded border bg-zinc-100 dark:bg-zinc-700 dark:border-zinc-600" />
      </div>

      <!-- 反向買入張數 -->
      <div v-if="tab === 'reverse'">
        <label class="font-medium">我要買幾張？</label>
        <input v-model.number="buyShares" type="number"
               class="w-full mt-1 p-2 rounded border bg-zinc-100 dark:bg-zinc-700 dark:border-zinc-600" />
      </div>
    </div>

    <!-- Calc -->
    <button
      class="w-full py-2 rounded-lg bg-blue-600 text-white font-bold hover:bg-blue-700"
      @click="calculate"
    >
      開始計算
    </button>

    <!-- Result -->
    <div
      v-if="result"
      class="mt-5 p-4 rounded-xl bg-zinc-200 dark:bg-zinc-700 text-lg"
    >
      <h2 class="text-xl font-bold mb-2">📘 計算結果</h2>

      <p v-if="tab === 'avg'">
        👉 你需要再買
        <span class="text-red-500 text-2xl">{{ result.needBuy }}</span> 張
      </p>

      <p v-if="tab === 'reverse'">
        👉 買 {{ buyShares }} 張後，均價會變成：
        <span class="text-green-400 text-2xl">{{ result.newAvg }}</span> 元
      </p>

      <div class="mt-4 space-y-1 text-base">
        <p>📌 原持有金額：{{ result.originalCost }} 元</p>
        <p>📌 本次投入：{{ result.addCost }} 元</p>
        <p>📌 合計總成本：{{ result.totalCost }} 元</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, defineProps } from "vue";

const props = defineProps({
  currentShares: { type: Number, default: 50 },
  currentAvg: { type: Number, default: 55 },
  marketPrice: { type: Number, default: 31 },
  targetAvg: { type: Number, default: 45 },
  buyShares: { type: Number, default: 10 },
});

const tab = ref("avg");

// 基本輸入
const currentShares = ref(props.currentShares);
const currentAvg = ref(props.currentAvg);
const marketPrice = ref(props.marketPrice);
const targetAvg = ref(props.targetAvg);

// 反向購買
const buyShares = ref(props.buyShares);

const result = ref(null);

const calculate = () => {
  const cs = currentShares.value;
  const ca = currentAvg.value;
  const mp = marketPrice.value;
  const originalCost = cs * ca;

  if (tab.value === "avg") {
    const ta = targetAvg.value;

    // 解方程式
    const numerator = cs * ca - ta * cs;
    const denominator = ta - mp;
    let x = Math.ceil(numerator / denominator);

    const addCost = x * mp;
    const total = originalCost + addCost;

    result.value = {
      needBuy: x,
      originalCost,
      addCost,
      totalCost: total,
    };
  } else {
    const x = buyShares.value;
    const newAvg = ((cs * ca) + (x * mp)) / (cs + x);

    const addCost = x * mp;
    const total = originalCost + addCost;

    result.value = {
      newAvg: newAvg.toFixed(2),
      originalCost,
      addCost,
      totalCost: total,
    };
  }
};
</script>
