<script lang="ts" setup>

import ListItem from './ListItem.vue'
import '../styles/TodoList.css'

import {
  ref,
  computed,
  onMounted
} from 'vue'

import type { Ref } from 'vue'

type Item = {
  title: string,
  checked?: boolean
}

const storageItems: Ref<Item[]> = ref([])

const setToStorage = (
  items: Item[]
): void => {

  localStorage.setItem(
    'list-items',
    JSON.stringify(items)
  )

}

const getFromStorage = (): Item[] | [] => {

  const stored =
    localStorage.getItem('list-items')

  if (stored) {
    return JSON.parse(stored)
  }

  return []

}

const initListItems = (): void => {

  if (storageItems.value?.length === 0) {

    const listItems = [

      {
        title: 'Crear una aplicación de lista de tareas',
        checked: true
      },

      {
        title: 'Predecir el clima',
        checked: false
      },

      {
        title: 'Leer algunos cómics',
        checked: false
      },

      {
        title: 'Vamos a cocinar',
        checked: false
      },

      {
        title: 'Levantar pesas',
        checked: false
      },

      {
        title: 'Registrar mis gastos',
        checked: false
      },

      {
        title: 'Organizar una noche de juegos',
        checked: false
      },

      {
        title: 'Aprender un nuevo idioma',
        checked: false
      },

      {
        title: 'Publicar mi trabajo'
      }

    ]

    setToStorage(listItems)

    storageItems.value = listItems

  }

}

onMounted(() => {

  initListItems()

  storageItems.value =
    getFromStorage()

})

const findItemInList = (
  item: Item
): Item | undefined => {

  return storageItems.value.find(

    (itemInList: Item) =>

      itemInList.title === item.title

  )

}

const toggleItemChecked = (
  item: Item
): void => {

  item.checked = !item.checked

}

const updateItem = (
  item: Item
): void => {

  const updatedItem =
    findItemInList(item)

  if (updatedItem) {

    toggleItemChecked(updatedItem)

    setToStorage(
      storageItems.value
    )

  }

}

const sortedList = computed(() =>

  [...storageItems.value].sort(

    (a, b) =>

      (a.checked ? 1 : 0) -
      (b.checked ? 1 : 0)

  )

)

</script>

<template>

  <section class="todo-list">

    <div class="list-meta">

      <p>
        Marca las tareas completadas. Se guardan automáticamente en tu navegador.
      </p>

      <span class="count-chip">
        {{ sortedList.filter((item) => item.checked).length }} / {{ sortedList.length }} completadas
      </span>

    </div>

    <ul>

      <li
        v-for="(item, key) in sortedList"
        :key="key"
      >

        <ListItem
          :is-checked="item.checked"
          @click.prevent="updateItem(item)"
        >

          {{ item.title }}

        </ListItem>

      </li>

    </ul>

  </section>

</template>