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
          :class="{ disabled: !isInputValid }"
      >
        >_
      </button>
    </view>

    <scroll-view class="history-view" scroll-y="true">
      <block v-for="(item, index) in history" :key="item.isTemp ? item.desc : item.date">
        <text @click="initModify(item, index)">
          {{ customHistoryFormatPart1(item) }}
        </text>
        <text>
          {{ customHistoryFormatPart2(item) }}<br>
        </text>
      </block>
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
      isReadOnly: false,
      BALANCE_KEY: 'balance',
      HISTORY_KEY: 'history',
      HISTORY_RETENTION_YEARS: 3,
      CREATE_REGEX: /^[\u4e00-\u9fa5a-zA-Z]+\+?[1-9]\d*$/,
      EXPORT_KEY: '导出',
      IMPORT_KEY: '导入',
      DAY_MODE_KEY: '日',
      MONTH_MODE_KEY: '月',
      UPDATE_REGEX: /^修改[1-9]\d*[\u4e00-\u9fa5a-zA-Z]+\+?[1-9]\d*$/,
      DELETE_REGEX: /^删除[1-9]\d*$/,
      touchNum : {},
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
      this.history = storedHistory || [];
      this.isReadOnly = false;
    },
    getHandlers() {
      return [
        {
          judge: () => !this.isReadOnly && this.DELETE_REGEX.test(this.accountInput),
          handler: () => {
            // 删除
            const inputArr = this.parseInput(this.accountInput);
            const position = parseInt(inputArr[1]);
            if (position > this.history.length) {
              this.showToast('未找到记录', 'error');
              this.clearInput();
              return;
            }
            const oldMoney = this.history[position - 1].money;
            this.history.splice(position - 1, 1);
            this.balance -= oldMoney;
            this.clearInput();
            this.storeData();
          }
        },
        {
          judge: () => !this.isReadOnly && this.CREATE_REGEX.test(this.accountInput),
          handler: () => {
            // 更新余额
            const inputRecord = this.parseCreateInput(this.accountInput);
            this.balance = this.balance ? this.balance + inputRecord.money : inputRecord.money;

            // 更新历史记录
            this.history.unshift(inputRecord);
            this.clearInput();
            this.storeData();
          }
        },
        {
          judge: () => this.MONTH_MODE_KEY === this.accountInput,
          handler: () => {
            const resultHistory = [];
            const monthArr = this.getRecentHistoryMonths();
            monthArr.forEach(item => resultHistory.push(...this.getSingleMonthData(item)));
            this.history = resultHistory;
            this.isReadOnly = true;
            this.clearInput();
          },
        },
        {
          judge: () => this.accountInput === this.DAY_MODE_KEY,
          handler: () => {
            this.initData();
            this.clearInput();
          },
        },
        {
          judge: () => !this.isReadOnly && this.UPDATE_REGEX.test(this.accountInput),
          handler: () => {
            // 找到位置替换描述和金额, 再更新余额即可
            const inputArr = this.parseInput(this.accountInput);
            const position = parseInt(inputArr[1]);
            if (position > this.history.length) {
              this.showToast('未找到记录', 'error');
              this.clearInput();
              return;
            }
            const newRecord = this.parseCreateInput(inputArr[2] + inputArr[3]);
            const oldMoney = this.history[position - 1].money;
            this.history[position - 1].money = newRecord.money;
            this.history[position - 1].desc = newRecord.desc;
            this.balance -= oldMoney;
            this.balance += newRecord.money;
            this.clearInput();
            this.storeData();
          }
        },
        {
          judge: () => this.accountInput === this.EXPORT_KEY,
          handler: () => {
            // 导出
            uni.setClipboardData({
              data: this.IMPORT_KEY + JSON.stringify({balance: this.balance, history: this.history}),
              success: function () {
              }
            });
            this.clearInput();
          },
        },
        {
          judge: () => this.accountInput.startsWith(this.IMPORT_KEY + '{'),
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
          },
        },
      ];
    },
    handle() {
      if (!this.isInputValid) {
        return;
      }
      uni.vibrateShort();
      for (const {judge, handler} of this.getHandlers()) {
        if (judge()) {
          handler();
          return;
        }
      }
    },
    getSingleMonthData(period) {
      // Group records by year and month so same-numbered months from different years do not mix.
      const tempHistory = this.history.filter(item => {
        const itemDate = new Date(item.date);
        return period.year === itemDate.getFullYear() && period.month === itemDate.getMonth() + 1;
      });
      if (!tempHistory.length > 0) {
        return [];
      }
      // Merge items that share the same desc: sum their money and keep the newest item's date.
      const mergedMap = new Map();
      for (const item of tempHistory) {
        const mergedItem = mergedMap.get(item.desc);
        if (mergedItem) {
          mergedItem.money += item.money;
          if (new Date(item.date).getTime() > new Date(mergedItem.date).getTime()) {
            mergedItem.date = item.date;
          }
        } else {
          mergedMap.set(item.desc, {desc: item.desc, money: item.money, date: item.date});
        }
      }
      const mergedHistory = Array.from(mergedMap.values());
      mergedHistory.sort((a, b) => {
        const aMoney = a.money;
        const bMoney = b.money;
        if (aMoney < 0 && bMoney < 0) {
          return aMoney - bMoney; // 小于 0 的数，从小到大排序
        } else if (aMoney >= 0 && bMoney >= 0) {
          return bMoney - aMoney; // 大于等于 0 的数，从大到小排序
        } else {
          return aMoney < 0 ? -1 : 1; // 小于 0 的数排在前面
        }
      });
      let cost = 0;
      let get = 0;
      for (const history of mergedHistory) {
        history.money < 0 ? cost += history.money : get += history.money
      }
      const monthLabel = `${String(period.year).substring(2, 4)}年${String(period.month)}月`;
      mergedHistory.unshift({desc: `${monthLabel}收入`, money: get, isTemp: true});
      mergedHistory.unshift({desc: `${monthLabel}支出`, money: cost, isTemp: true});
      return mergedHistory;
    },
    clearInput() {
      // 清空输入框
      this.accountInput = '';
      this.isInputValid = false;
    },
    storeData() {
      // Keep records from the last configured number of years.
      const cutoffDate = new Date();
      cutoffDate.setFullYear(cutoffDate.getFullYear() - this.HISTORY_RETENTION_YEARS);
      const storeHistory = this.history.filter(item => {
        const itemDate = new Date(item.date);
        return itemDate.toString() !== 'Invalid Date' && itemDate >= cutoffDate;
      });
      uni.setStorageSync(this.HISTORY_KEY, storeHistory);
      uni.setStorageSync(this.BALANCE_KEY, this.balance);
    },
    parseInput(str) {
      const result = [];
      let i = 0;
      while (i < str.length) {
        const current = str[i];
        if (current === '+' && this.isDigit(str[i + 1])) {
          // 匹配带+号的数字
          let j = i + 1;
          while (j < str.length && this.isDigit(str[j])) j++;
          result.push(str.substring(i, j));
          i = j;
        } else if (this.isDigit(current)) {
          // 匹配不带+号的数字
          let j = i;
          while (j < str.length && this.isDigit(str[j])) j++;
          result.push(str.substring(i, j));
          i = j;
        } else {
          // 匹配中英文部分
          let j = i;
          while (j < str.length && !this.isDigit(str[j]) && str[j] !== '+') j++;
          result.push(str.substring(i, j));
          i = j;
        }
      }
      return result;
    },
    isDigit(c) {
      return c >= '0' && c <= '9';
    },
    parseCreateInput(input) {
      const inputArr = this.parseInput(input);
      const desc = inputArr[0];
      const money = inputArr[1].startsWith('+') ? parseInt(inputArr[1].slice(1)) : -parseInt(inputArr[1]);
      return {desc, money, date: new Date()}
    },
    showToast(title, type) {
      uni.showToast({
        title: title,
        icon: type,
        duration: 1500
      });
    },
    customHistoryFormatPart1(history) {
      return history.date ? moment(new Date(history.date)).format('MM/DD') + ' ' : '';
    },
    customHistoryFormatPart2(history) {
      return `${history.desc}${history.money > 0 ? '+' : ''}${Math.abs(history.money)}`;
    },
    onInputChanged() {
      this.isInputValid = this.getHandlers().some(item => item.judge());
    },
    getRecentHistoryMonths() {
      const currentDate = new Date();
      return Array.from({length: this.HISTORY_RETENTION_YEARS * 12 + 1}, (_, i) => {
        const monthDate = new Date(currentDate.getFullYear(), currentDate.getMonth() - i, 1);
        return {
          year: monthDate.getFullYear(),
          month: monthDate.getMonth() + 1,
        };
      });
    },
    initModify(history, index) {
      if (this.isReadOnly) {
        return;
      }
      // 改成双击
      if (!this.touchNum[index]) {
        this.touchNum[index] = 0;
      }
      this.touchNum[index]++
      setTimeout(() => {
        if (this.touchNum[index] >= 2) {
          uni.vibrateShort();
          this.accountInput = `修改${index + 1}${history.desc}${history.money > 0 ? '+' : ''}${Math.abs(history.money)}`;
          this.isInputValid = true;
        }
        this.touchNum[index] = 0;
      }, 250)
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
  height: 460upx;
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
  margin: 10upx 10upx 0;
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
  color:#ffffff;
  background-color:#07c060;
  border-color:#07c060;
  &:after {
    border: none;
  }
  &.disabled {
    color: #cdf2e0 !important;
    background-color:#9be6bf !important;
    border-color:#9be6bf !important
  }
}

.history-view {
  flex: 1;
  font-size: 70upx;
  margin: 0 30upx;
  overflow-y: scroll;
  width: auto;
}
</style>
