<template>
  <b-container style="max-width: 700px;">

    <b-row>
      <b-col class="mx-auto" style="width: 20rem;">
        <b-card class="mb-3">
          <b-card-body class="text-center">
            {{ formula }}
          </b-card-body>
        </b-card>
      </b-col>
    </b-row>

    <b-row>
      <b-col cols="3">
        <b-button variant="dark" class="w-100 btn-lg mb-3" v-on:click="clear">C</b-button>
      </b-col>
      <b-col cols="3">
        <b-button variant="dark" class="w-100 btn-lg mb-3" v-on:click="negate">+/-</b-button>
      </b-col>
      <b-col cols="3">
        <b-button variant="dark" class="w-100 btn-lg mb-3" v-on:click="percent">%</b-button>
      </b-col>
      <b-col cols="3">
        <b-button variant="dark" class="w-100 btn-lg mb-3" v-on:click="append('/')">÷</b-button>
      </b-col>
    </b-row>

    <b-row>
      <b-col cols="3">
        <b-button variant="light" class="w-100 btn-lg mb-3" v-on:click="append('7')">7</b-button>
      </b-col>
      <b-col cols="3">
        <b-button variant="light" class="w-100 btn-lg mb-3" v-on:click="append('8')">8</b-button>
      </b-col>
      <b-col cols="3">
        <b-button variant="light" class="w-100 btn-lg mb-3" v-on:click="append('9')">9</b-button>
      </b-col>
      <b-col cols="3">
        <b-button variant="dark" class="w-100 btn-lg mb-3" v-on:click="append('*')">x</b-button>
      </b-col>
    </b-row>

    <b-row>
      <b-col cols="3">
        <b-button variant="light" class="w-100 btn-lg mb-3" v-on:click="append('4')">4</b-button>
      </b-col>
      <b-col cols="3">
        <b-button variant="light" class="w-100 btn-lg mb-3" v-on:click="append('5')">5</b-button>
      </b-col>
      <b-col cols="3">
        <b-button variant="light" class="w-100 btn-lg mb-3" v-on:click="append('6')">6</b-button>
      </b-col>
      <b-col cols="3">
        <b-button variant="dark" class="w-100 btn-lg mb-3" v-on:click="append('-')">-</b-button>
      </b-col>
    </b-row>

    <b-row>
      <b-col cols="3">
        <b-button variant="light" class="w-100 btn-lg mb-3" v-on:click="append('1')">1</b-button>
      </b-col>
      <b-col cols="3">
        <b-button variant="light" class="w-100 btn-lg mb-3" v-on:click="append('2')">2</b-button>
      </b-col>
      <b-col cols="3">
        <b-button variant="light" class="w-100 btn-lg mb-3" v-on:click="append('3')">3</b-button>
      </b-col>
      <b-col cols="3">
        <b-button variant="dark" class="w-100 btn-lg mb-3" v-on:click="append('+')">+</b-button>
      </b-col>
    </b-row>

    <b-row>
      <b-col cols="6">
        <b-button variant="light" class="w-100 btn-lg mb-3" v-on:click="append('0')">0</b-button>
      </b-col>
      <b-col cols="3">
        <b-button variant="light" class="w-100 btn-lg mb-3" v-on:click="append('.')">.</b-button>
      </b-col>
      <b-col cols="3">
        <b-button variant="dark" class="w-100 btn-lg mb-3" v-on:click="evaluate">=</b-button>
      </b-col>
    </b-row>

  </b-container>
</template>

<script>
export default {
  data() {
    return {
      formula: '',
      // result: ''
    }
  },
  methods: {
    /*
     * FUNCTION: evaluate()
     * PARAMETERS: none
     * FUNCTIONALITY: evaluate() was already written by instructors.
     */
    evaluate() {
      try {
        /* WARNING! Never use eval in production code. */
        // eslint-disable-next-line no-eval
        let result = eval(this.formula)
        this.formulaAlert = false
        this.formula = result
        // this.result = result // added by me
      } catch (exception) {
        this.formulaAlert = true
      }
    },

    /*
     * FUNCTION: append()
     * PARAMETERS: value: Value to be appended to end of string.
     * FUNCTIONALITY: append() first checks to see if this.formula has been set.
     * If not, then it just replaces the value. If it has been set, it adds the
     * user input string (the button pressed) to the end of this.formula.
     */
    append(value) {
      console.log(value);
      // TODO: append value to this.formula
      var str = this.formula.toString()
      var val = value.toString()
      str = str + val
      this.formula = str
    },

    /*
     * FUNCTION: backspace()
     * PARAMETERS: none
     * FUNCTIONALITY: backspace() uses slice() to cut the last character off from
     * the string. It uses toString() to ensure that this.formula is a string
     * (otherwise this function would not work when deleting the last character
     * from a result).
     */
    backspace() {
      var str = this.formula.toString()
      str = str.slice(0, -1)
      this.formula = str
    },

    /*
     * FUNCTION: clear()
     * PARAMETERS: none
     * FUNCTIONALITY: clear() clears the current formula by setting this.formula
     * to an empty string.
     */
    clear() {
      console.log("clear")
      this.formula = ''
      //this.result = ''
    },

    /*
     * FUNCTION: negate()
     * PARAMETERS: none
     * FUNCTIONALITY: negate() negates the current formula to either +/-.
     */
     negate() {
      var str = this.formula.toString()
      var negate = '-1*' + str
      this.formula = negate
      this.evaluate
    },

      /*
     * FUNCTION: percent()
     * PARAMETERS: none
     * FUNCTIONALITY: percent() takes the current value and makes it a percentage.
     */
     percent() {
      var str = this.formula.toString()
      var percent = str + '/100'
      this.formula = percent
      this.evaluate
    }
  }
}
</script>
