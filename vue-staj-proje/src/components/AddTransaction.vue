<template>
  <h3>Yeni İşlem Ekle</h3>
  <form id="form" @submit.prevent="onSubmit">
    <div class="form-control">
      <label for="text">Text</label>
      <input
        type="text"
        id="text"
        placeholder="İşlem Türü Girin"
        v-model="text"
      />
    </div>
    <div class="form-control">
      <label for="amount"
        >Değer <br />
        (negatif - eksi bakiye, positif - artı bakiye)</label
      >
      <input
        type="text"
        id="amount"
        placeholder="İşlem değerini girin"
        v-model="amount"
      />
    </div>
    <button class="btn">İşlem-Hareket Ekle</button>
  </form>
</template>

<script setup>
import { useToast } from "vue-toastification";
import { ref } from "vue";

const text = ref("");
const amount = ref("");

// Get toast interface
const toast = useToast();

const emit = defineEmits(["transactionSubmitted"]);

const onSubmit = () => {
  if (!text.value || !amount.value) {
    // Display a toast error message if either field is empty
    toast.error("Both fields must be filled.");
    return;
  }

  const transactionData = {
    text: text.value,
    amount: parseFloat(amount.value),
  };

  emit("transactionSubmitted", transactionData);

  // Clear form fields
  text.value = "";
  amount.value = "";
};
</script>
