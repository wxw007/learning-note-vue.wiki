<input v-model="dataObj.vehiclePrice" class="weui-input" type="text" @input="formatNum($event, 'vehiclePrice')"  placeholder="请输入车辆价格" />

***

` formatNum(e, p) {
            // 通过正则过滤小数点后两位
            this.dataObj[p] = (e.target.value.match(/^\d*(\.?\d{0,2})/g)[0]) || null
        }`

