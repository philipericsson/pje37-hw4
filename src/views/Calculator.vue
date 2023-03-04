<template>
  <b-container style="max-width: 700px;">

    <b-row>
      <b-col class="mx-auto" style="width: 20rem;">
        <b-card class="mb-3">
          <b-card-body class="text-center">
            Calculator output goes here
          </b-card-body>
        </b-card>
      </b-col>
    </b-row>

    <b-row>
      <b-col cols="3">
        <b-button variant="dark" class="w-100 btn-lg mb-3">C</b-button>
      </b-col>
      <b-col cols="3">
        <b-button variant="dark" class="w-100 btn-lg mb-3">+/-</b-button>
      </b-col>
      <b-col cols="3">
        <b-button variant="dark" class="w-100 btn-lg mb-3">%</b-button>
      </b-col>
      <b-col cols="3">
        <b-button variant="dark" class="w-100 btn-lg mb-3">÷</b-button>
      </b-col>
    </b-row>

    <b-row>
      <b-col cols="3">
        <b-button variant="light" class="w-100 btn-lg mb-3">7</b-button>
      </b-col>
      <b-col cols="3">
        <b-button variant="light" class="w-100 btn-lg mb-3">8</b-button>
      </b-col>
      <b-col cols="3">
        <b-button variant="light" class="w-100 btn-lg mb-3">9</b-button>
      </b-col>
      <b-col cols="3">
        <b-button variant="dark" class="w-100 btn-lg mb-3">x</b-button>
      </b-col>
    </b-row>

    <b-row>
      <b-col cols="3">
        <b-button variant="light" class="w-100 btn-lg mb-3">4</b-button>
      </b-col>
      <b-col cols="3">
        <b-button variant="light" class="w-100 btn-lg mb-3">5</b-button>
      </b-col>
      <b-col cols="3">
        <b-button variant="light" class="w-100 btn-lg mb-3">6</b-button>
      </b-col>
      <b-col cols="3">
        <b-button variant="dark" class="w-100 btn-lg mb-3">-</b-button>
      </b-col>
    </b-row>

    <b-row>
      <b-col cols="3">
        <b-button variant="light" class="w-100 btn-lg mb-3">1</b-button>
      </b-col>
      <b-col cols="3">
        <b-button variant="light" class="w-100 btn-lg mb-3">2</b-button>
      </b-col>
      <b-col cols="3">
        <b-button variant="light" class="w-100 btn-lg mb-3">3</b-button>
      </b-col>
      <b-col cols="3">
        <b-button variant="dark" class="w-100 btn-lg mb-3">+</b-button>
      </b-col>
    </b-row>

    <b-row>
      <b-col cols="6">
        <b-button variant="light" class="w-100 btn-lg mb-3">0</b-button>
      </b-col>
      <b-col cols="3">
        <b-button variant="light" class="w-100 btn-lg mb-3">.</b-button>
      </b-col>
      <b-col cols="3">
        <b-button variant="dark" class="w-100 btn-lg mb-3">=</b-button>
      </b-col>
    </b-row>

  </b-container>
</template>

<script>
export default {
  data() {
    return {
      formula: ''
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
    }
  }
}
</script>
