<template>
  <div>
    <input min="0" type="number" @input="changeAmount($event.target.value)" placeholder="Введите кол-во"><br>
    <button @click="convert()">Тыкните</button>
  </div>
</template>

<script>

export default {
    name: 'InputItem',
    props: {
        changeAmount: {
            type: Function,
            require: true
        },
        convert: {
            type: Function,
            require: true
        }
    }
}
</script>

<style>

    input {
        outline: none;
        border-radius: 3px;
        border: 0;
        padding: 10px 15px;
        background-color: #fafafa;
        color: #333;
        width: 500px;
        position: relative;
        top: -50px;
        font-size: 1.2em;
    }

    button {
        padding: 5px 15px;
        font-size: 20px;
        background-color: #fafafa;
        position: relative;
        top: -30px;
        cursor: pointer;
        transition: all 0.3s ease-in-out;
        border: 0;
    }

    button:hover {
        background-color: #d8d3d3;
    }

</style>
