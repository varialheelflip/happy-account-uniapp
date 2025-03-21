<template>
  <view class="container">
    <view class="balance-view">{{ balance }}</view>

    <view class="input-area">
     <input
        v-model="accountInput"
        placeholder="请输入表达式"
        class="input-box"
        @input="onInputChanged"
		    maxlength="15000"
      />
      <button
        :disabled="!isInputValid"
        @longpress="handle"
        class="add-button"
		type="primary"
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
      BALANCE_KEY: 'balance',
      HISTORY_KEY: 'history',
      INPUT_REGEX: /^[\u4e00-\u9fa5a-zA-Z]+\+?[1-9]\d*$/,
      EXPORT_KEY: '导出',
      IMPORT_KEY: '导入',
      UPDATE_REGEX: /^修改[1-9]\d*[\u4e00-\u9fa5a-zA-Z]+\+?[1-9]\d*$/,
      DELETE_REGEX: /^删除[1-9]\d*$/,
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
      this.history = storedHistory ?? [];
    },
    getHandlers() {
      return [
        { judge: () => this.DELETE_REGEX.test(this.accountInput),
          handler: () => {
            // 删除
            const inputRecord = this.parseInput(this.accountInput);
            const position = -(inputRecord.money);
            if (position > this.history.length) {
              this.showToast('未找到记录', 'error');
            }
            const oldMoney = this.history[position - 1].money;
            this.history.splice(position - 1, 1);
            this.balance -= oldMoney;
            this.clearInput();
            this.storeData();
          }
        },
        { judge: () => this.INPUT_REGEX.test(this.accountInput),
          handler: () => {
            // 更新余额
            const inputRecord = this.parseInput(this.accountInput);
            // this.balance += inputRecord.money;
            this.balance = this.balance ? this.balance + inputRecord.money : inputRecord.money;

            // 更新历史记录
            this.history.unshift(inputRecord);
            if (this.history.length > 100) {
              this.history.pop();
            }
            this.clearInput();
            this.storeData();
          }
        },
        { judge: () => this.accountInput === this.EXPORT_KEY,
          handler: () => {
            // 导出
            uni.setClipboardData({
              data: this.IMPORT_KEY + JSON.stringify({ balance: this.balance, history: this.history }),
              success: function () {
              }
            });
            this.clearInput();
          }
        },
        { judge: () => this.accountInput.startsWith(this.IMPORT_KEY + '{'),
          handler: () => {
            // 导入
            try {
              const obj = JSON.parse(this.accountInput.slice(this.IMPORT_KEY.length));
              this.balance = obj.balance;
              this.history = obj.history;
              this.showToast('导入成功', 'success');
              this.clearInput();
              this.storeData();
            } catch (error) {
              this.showToast('导入失败', 'error');
              this.clearInput();
            }
          }
        },
      ];
    },
    handle() {
      if(!this.isInputValid) {
        return;
      }
      uni.vibrateShort();
      for (const { judge, handler } of this.getHandlers()) {
        if (judge()) {
          handler();
          return;
        }
      }
    },
    clearInput() {
      // 清空输入框
      this.accountInput = '';
      this.isInputValid = false;
    },
    storeData() {
      // 持久化数据
      uni.setStorageSync(this.BALANCE_KEY, this.balance);
      uni.setStorageSync(this.HISTORY_KEY, this.history);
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
    showToast(title, type) {
      uni.showToast({
        title: title,
        icon: type,
        duration: 1500
      });
    },
    customHistoryFormat(history) {
      // 自定义格式输出，类似 Java 的 toString()
      const formatDate = moment(new Date(history.date)).format('MM/DD');
      return `${formatDate} ${history.desc}${history.money > 0 ? '+' : ''}${Math.abs(history.money)}`;
    },
    onInputChanged() {
      this.isInputValid = this.getHandlers().some(item => item.judge());
    }
  }
};
</script>

<style>
.container {
  display: flex;
  flex-direction: column;
  height: 100vh;
}

.balance-view {
  background-color: #eeb600;
  color: #ffffff;
  height: 450upx;
  font-size: 260upx;
  text-align: center;
  display: flex;
    justify-content: center;
    align-items: center;
	  padding-top: 80upx;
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
  border-bottom: 1rpx solid #D3D3D3;
  padding: 22rpx;
}

.add-button {
  flex: 1;
 font-size: 50upx;
  	border-radius: 20upx;
}

.history-view {
  flex:1;
  font-size: 70upx;
  margin: 20upx;
  overflow-y: scroll;
}
</style>
