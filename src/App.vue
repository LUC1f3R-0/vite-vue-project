<script setup>
import { reactive } from "vue";

const names = reactive({ count: 0, fName: "thushara", lName: "thilan" });

const click_second = () => {
  (names.fName = "this is the first name"),
    (names.lName = "this is the last name");
};

const increse = () => {
  names.count++;
};
</script>

<template>
  <div>
    <h5>Age: {{ names.count }}</h5>
    <h5>First Name: {{ names.fName }}</h5>
    <h5>Last Name: {{ names.lName }}</h5>
  </div>
  <div>
    <button @click="click_second">change</button>
  </div>
  <div>
    <button @click="increse">+</button>
  </div>
</template>
