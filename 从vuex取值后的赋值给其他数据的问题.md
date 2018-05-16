通过...mapState({})获取到vuex数据后，若想再赋值给其他数数据: 例如 "...mapState({"module",["a"]})", 赋值给数据b, 若直接在data中写 b: this.a, 则会出现能渲染数据，可是数据实际上是undefined的情况。

解决办法： 在created函数进行赋值。 created(){ b: this.a }。

注意：1.从vuex获取数据后若要赋值，都不要在data里直接赋值。
2.在mounted赋值也可以，不过必须保证data里不进行赋值，否则数据会叠加，并且data里赋值的数据会undefined。

