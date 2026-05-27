<script lang="ts" setup>

import '../styles/ListItem.css'

defineProps<{
  isChecked?: boolean
}>()

</script>

<template>

  <label :class="{ checked: isChecked }">

    <input
      type="checkbox"
      :checked="isChecked"
    />

    <slot></slot>

  </label>

</template>