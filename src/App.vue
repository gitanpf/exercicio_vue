<template>
    <div class="calculadora">
        <h2>Calculadora</h2>

        <input type="number" v-model.number="num1">
        <select v-model="operacao">
        <option value="+">+</option>
        <option value="-">-</option>
        <option value="*">*</option>
        <option value="/">/</option>
        </select>
        <input type="number" v-model.number="num2">

        <div class="resultado">
        Resultado: {{ resultado }}
        </div>
    </div>
</template>

<script>
    export default {
    name: 'App',
    data() {
        return {
        num1: 0,
        num2: 0,
        operacao: "+"
        }
    },
    computed: {
        resultado() {
        switch(this.operacao){
            case "+": return this.num1 + this.num2
            case "-": return this.num1 - this.num2
            case "*": return this.num1 * this.num2
            case "/": return this.num2 !== 0 ? this.num1 / this.num2 : "Erro"
        }
        }
    }
    }
</script>

<style>

body { 
    font-family:'Roboto', sans-serif; 
    background: #EEAECA;
    background: radial-gradient(circle, rgba(238, 174, 202, 1) 0%, rgba(148, 187, 233, 1) 100%);
    }

.calculadora{
    background-color: #ffffff42;
    backdrop-filter: blur(10px);
    border-radius: 10px;
    align-items: center; 
    border: none;
    margin:50px auto;
    color: #767676;
    padding:20px;
    max-width:400px;
    border-radius:100px;
    text-align:center;
}

input, select { 
    max-width: 100px;
    text-align: center;
    padding:10px;
    margin:10px;
    font-size:16px; 
    background-color: #ffffff42;
    color: #767676;
    border: none;
}

.resultado {
    font-size:18px;
    margin-top:20px;
    color: #767676;
}

</style>