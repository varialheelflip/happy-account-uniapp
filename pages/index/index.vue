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
      <text v-for="(item, index) in history" :key="index">
	  {{ customHistoryFormat(item) }}<br>
	  </text>
    </scroll-view>
  </view>
</template>

<script>
import moment from '@/common/moment';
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
      this.history = storedHistory ? storedHistory : [];
    },
    onAdd() {
      // 更新余额
      const inputRecord = this.parseInput(this.accountInput);
      this.balance += inputRecord.money;

      // 更新历史记录
      this.history.unshift(inputRecord);
      if (this.history.length > 100) {
        this.history.pop();
      }

      // 持久化数据
      uni.setStorageSync(this.BALANCE_KEY, this.balance);
      uni.setStorageSync(this.HISTORY_KEY, this.history);

      // 清空输入框
      this.accountInput = '';
	  this.isInputValid = false;
    },
    parseInput(input) {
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

      const desc = input.substring(0, isAdd ? firstDigit - 1 : firstDigit);
      const diff = parseInt(input.substring(firstDigit)); // 获取从firstDigit开始的子字符串，并转为整数
      return { desc: desc, money: isAdd ? diff : -diff, date: new Date() }
    },
	customHistoryFormat(history) {
	  // 自定义格式输出，类似 Java 的 toString()
    const formatDate = moment(new Date(history.date)).format('MM/DD');
	  return `${formatDate} ${history.desc}${history.money > 0 ? '+' : ''}${Math.abs(history.money)}`;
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
}

.balance-view {
  background-color: #eeb600;
  color: #ffffff;
  height: 300upx;
  font-size: 230upx;
  text-align: center;
}

.input-area {
  display: flex;
  flex-direction: row;
  align-items: center;
  margin: 10upx;
}

.input-box {
  flex: 3;
  font-size: 60upx;
  border: none;
  border-bottom: 2rpx solid #D3D3D3;
  padding: 18rpx;
}

.add-button {
  flex: 1;
 font-size: 50upx;
  	background-color: #4264f7;
  	color: #fff;
  	border-radius: 20upx;
}

.history-view {
  font-size: 75upx;
}
</style>
