这两个不要一起用，computed 中没有 setter 会导致无法与输入框进行双向绑定。 若要动态赋值v-model，用watch

watch:{ resetVal(newVal){ this.val = newVal } }
