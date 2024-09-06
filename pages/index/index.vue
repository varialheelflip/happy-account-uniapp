<template>
  <view class="container">
    <view class="balance-view">{{ balance }}</view>

    <view class="input-area">
      <input
        v-model="accountInput"
        placeholder="请输入表达式"
        class="input-box"
        @input="onInputChanged"
      />
      <button
        :disabled="!isInputValid"
        @longpress="onAdd"
        class="add-button"
      >
        +
      </button>
    </view>

    <scroll-view class="history-view" scroll-y="true">
      <text v-for="(item, index) in history" :key="index">{{ item }}<br></text>
    </scroll-view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      balance: 0,
      accountInput: '',
      history: [],
      isInputValid: false,
      INPUT_REGEX: /^[\u4e00-\u9fa5a-zA-Z]+\+?\d+$/,
      BALANCE_KEY: 'balance',
      HISTORY_KEY: 'history'
    };
  },
  onLoad() {
    this.initData();
  },
  methods: {
    initData() {
      // 获取本地存储的余额和历史记录
      const storedBalance = uni.getStorageSync(this.BALANCE_KEY);
      const storedHistory = uni.getStorageSync(this.HISTORY_KEY);

      this.balance = storedBalance ? parseInt(storedBalance) : 0;
      this.history = storedHistory ? JSON.parse(storedHistory) : [];
    },
    onAdd() {
      // 更新余额
      const newBalance = this.parseBalance(this.balance, this.accountInput);
      this.balance = newBalance;

      // 更新历史记录
      this.history.unshift(this.accountInput);
      if (this.history.length > 10) {
        this.history.pop();
      }

      // 持久化数据
      uni.setStorageSync(this.BALANCE_KEY, this.balance);
      uni.setStorageSync(this.HISTORY_KEY, JSON.stringify(this.history));

      // 清空输入框
      this.accountInput = '';
    },
    parseBalance(preBalance, input) {
      let firstDigit = 0;
          let isAdd = false;
          const chars = input.split(''); // 将字符串转换为字符数组
      
          for (let i = 0; i < chars.length; i++) {
              if (chars[i] === '+') {
                  isAdd = true;
                  firstDigit = i + 1;
                  break;
              } else if (!isNaN(chars[i]) && chars[i] !== ' ') { // 判断是否是数字
                  firstDigit = i;
                  break;
              }
          }
      
          const diff = parseInt(input.substring(firstDigit)); // 获取从firstDigit开始的子字符串，并转为整数
          return isAdd ? preBalance + diff : preBalance - diff; // 根据符号决定加减
    },
    onInputChanged() {
      this.isInputValid = this.INPUT_REGEX.test(this.accountInput);
    }
  }
};
</script>

<style>
.container {
  display: flex;
  flex-direction: column;
  padding: 10px;
}

.balance-view {
  background-color: #008080;
  color: white;
  font-size: 50px;
  text-align: center;
  margin-bottom: 20px;
}

.input-area {
  display: flex;
  flex-direction: row;
  align-items: center;
  margin-bottom: 20px;
}

.input-box {
  flex: 3;
  font-size: 20px;
  border: 1px solid #ccc;
  padding: 5px;
  margin-right: 10px;
}

.add-button {
  flex: 1;
  font-size: 20px;
  background-color: #008080;
  color: white;
  border: none;
  padding: 10px;
}

.history-view {
  font-size: 80px;
}
</style>
