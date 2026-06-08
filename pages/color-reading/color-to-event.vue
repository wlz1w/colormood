<template>
  <view class="read-page">
    <view class="color-river" aria-hidden="true">
      <view class="river-layer river-one"></view>
      <view class="river-layer river-two"></view>
      <view class="river-layer river-three"></view>
    </view>

    <view class="page-content">
      <view class="topbar">
        <text class="date-text">颜色到事件</text>
        <text class="mode-pill">每色选 1-3 个</text>
      </view>

      <view class="hero">
        <text class="eyebrow">询问页 2</text>
        <text class="title">这些颜色，会让你想到哪些事？</text>
        <text class="desc">每个颜色最多选 3 个。自选色可以先命名，再选择它常出现的场景。</text>
      </view>

      <view class="color-list">
        <view v-for="color in colors" :key="color.key" class="color-card">
          <view class="color-head">
            <view class="color-title-wrap">
              <text class="big-dot" :style="{ background: color.value }"></text>
              <view>
                <text class="color-title">{{ color.name }}</text>
                <text class="color-subtitle">{{ color.hint }}</text>
              </view>
            </view>
            <input
              v-if="color.custom"
              class="custom-name"
              v-model="customNames[color.key]"
              placeholder="自选色名"
              placeholder-class="input-placeholder"
            />
          </view>

          <view class="option-grid">
            <view
              v-for="option in color.options"
              :key="`${color.key}-${option}`"
              class="option-chip"
              :class="{ active: isSelected(color.key, option) }"
              @tap="toggleOption(color.key, option)"
            >
              <text>{{ option }}</text>
            </view>
          </view>
        </view>
      </view>

      <button class="primary-action" @tap="nextStep">进入每日评估</button>
      <text class="bottom-note">每日评估会提供更细色板：每个色系含原色、亮色和暗色。</text>
    </view>
  </view>
</template>

<script>
export default {
  name: 'ColorToEvent',
  data() {
    return {
      answers: {},
      customNames: {
        customA: '',
        customB: ''
      },
      colors: [
        { key: 'red', name: '红', value: '#f2796f', hint: '紧绷 / 冲突 / 压力', options: ['冲突', '压力', '被催促', '太兴奋'] },
        { key: 'blue', name: '蓝', value: '#82b8ec', hint: '休息 / 修复 / 冷静', options: ['休息', '安静', '洗澡', '散步'] },
        { key: 'yellow', name: '黄', value: '#f2c75d', hint: '进展 / 成就 / 能量', options: ['新进展', '新成就', '期待', '被鼓励'] },
        { key: 'green', name: '绿', value: '#63bd9d', hint: '踏实 / 整理 / 身体', options: ['劳动', '整理', '做饭', '运动'] },
        { key: 'gray', name: '灰', value: '#a9a39b', hint: '麻木 / 重复 / 无聊', options: ['重复机械', '无聊', '低电量', '空白'] },
        { key: 'purple', name: '紫', value: '#9b80d9', hint: '复杂 / 敏感 / 内耗', options: ['纠结', '误解', '想太多', '不确定'] },
        { key: 'customA', name: '自选色 1', value: '#f6a799', hint: '由你定义', custom: true, options: ['亲密', '安全', '心动', '想念'] },
        { key: 'customB', name: '自选色 2', value: '#79d4d9', hint: '由你定义', custom: true, options: ['连接', '灵感', '自由', '新鲜'] }
      ]
    }
  },
  methods: {
    isSelected(colorKey, option) {
      return (this.answers[colorKey] || []).includes(option)
    },
    toggleOption(colorKey, option) {
      const current = this.answers[colorKey] || []
      if (current.includes(option)) {
        this.answers = {
          ...this.answers,
          [colorKey]: current.filter(item => item !== option)
        }
        return
      }
      if (current.length >= 3) {
        uni.showToast({
          title: '每个颜色最多选 3 个',
          icon: 'none'
        })
        return
      }
      this.answers = {
        ...this.answers,
        [colorKey]: [...current, option]
      }
    },
    nextStep() {
      uni.setStorageSync('colorToEventAnswers', {
        answers: this.answers,
        customNames: this.customNames
      })
      uni.navigateTo({
        url: '/pages/color-reading/ready'
      })
    }
  }
}
</script>

<style scoped>
.read-page {
  min-height: 100vh;
  position: relative;
  overflow: hidden;
  background: linear-gradient(180deg, #e9f9fa 0%, #fff8ef 100%);
}

.color-river {
  position: absolute;
  left: -20%;
  top: -12%;
  width: 140%;
  height: 42vh;
  filter: blur(38rpx);
  opacity: 0.82;
  transform: rotate(-8deg);
}

.river-layer {
  position: absolute;
  left: 0;
  width: 180%;
  height: 150rpx;
  border-radius: 999rpx;
  animation: colorFlow 12s ease-in-out infinite;
}

.river-one { top: 40rpx; background: linear-gradient(90deg, #79d4d9, #82b8ec, #f2c75d, #79d4d9); }
.river-two { top: 150rpx; background: linear-gradient(90deg, #f2c75d, #f2796f, #9b80d9, #f2c75d); animation-duration: 15s; animation-delay: -3s; opacity: 0.68; }
.river-three { top: 250rpx; background: linear-gradient(90deg, #63bd9d, #79d4d9, #f6a799, #63bd9d); animation-duration: 18s; animation-delay: -7s; opacity: 0.54; }

@keyframes colorFlow {
  0%, 100% { transform: translateX(-18%); }
  50% { transform: translateX(2%); }
}

.page-content {
  position: relative;
  z-index: 2;
  min-height: 100vh;
  padding: 88rpx 40rpx 52rpx;
  display: flex;
  flex-direction: column;
}

.topbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20rpx;
}

.date-text {
  color: #207e8d;
  font-size: 28rpx;
  font-weight: 700;
}

.mode-pill {
  height: 58rpx;
  padding: 0 20rpx;
  border: 1rpx solid rgba(255, 255, 255, 0.7);
  border-radius: 999rpx;
  display: flex;
  align-items: center;
  color: #5f7778;
  background: rgba(255, 253, 248, 0.48);
  backdrop-filter: blur(20rpx);
  font-size: 23rpx;
}

.hero {
  margin-top: 54rpx;
  display: flex;
  flex-direction: column;
}

.eyebrow {
  color: #207e8d;
  font-size: 26rpx;
  font-weight: 800;
}

.title {
  margin-top: 18rpx;
  color: #123f48;
  font-size: 50rpx;
  line-height: 1.18;
  font-weight: 900;
}

.desc {
  margin-top: 18rpx;
  color: #5f6f6e;
  font-size: 28rpx;
  line-height: 1.58;
}

.color-list {
  margin-top: 34rpx;
  display: flex;
  flex-direction: column;
  gap: 20rpx;
}

.color-card {
  padding: 22rpx 24rpx;
  border: 1rpx solid rgba(176, 218, 220, 0.5);
  border-radius: 32rpx;
  background: rgba(255, 253, 248, 0.8);
  backdrop-filter: blur(20rpx);
  box-shadow: 0 14rpx 34rpx rgba(43, 54, 56, 0.08);
}

.color-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20rpx;
}

.color-title-wrap {
  display: flex;
  align-items: center;
  gap: 16rpx;
}

.big-dot {
  width: 48rpx;
  height: 48rpx;
  border-radius: 50%;
  box-shadow: inset 0 0 0 1rpx rgba(18, 63, 72, 0.16);
}

.color-title {
  display: block;
  color: #123f48;
  font-size: 31rpx;
  font-weight: 900;
}

.color-subtitle {
  margin-top: 4rpx;
  display: block;
  color: #667575;
  font-size: 23rpx;
}

.custom-name {
  width: 160rpx;
  height: 58rpx;
  padding: 0 16rpx;
  border-radius: 20rpx;
  color: #123f48;
  font-size: 24rpx;
  background: rgba(255, 253, 248, 0.78);
  border: 1rpx solid rgba(176, 218, 220, 0.38);
}

.input-placeholder {
  color: rgba(95, 111, 110, 0.58);
}

.option-grid {
  margin-top: 18rpx;
  display: flex;
  flex-wrap: wrap;
  gap: 14rpx;
}

.option-chip {
  min-width: 138rpx;
  height: 58rpx;
  padding: 0 18rpx;
  border-radius: 999rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #5f6f6e;
  font-size: 24rpx;
  font-weight: 800;
  background: rgba(255, 253, 248, 0.72);
  border: 2rpx solid rgba(176, 218, 220, 0.34);
}

.option-chip.active {
  color: #123f48;
  border-color: #123f48;
  background: rgba(233, 249, 250, 0.9);
}

.primary-action {
  height: 104rpx;
  margin-top: 30rpx;
  border: 0;
  border-radius: 34rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #fffdf8;
  background: #123f48;
  font-size: 32rpx;
  font-weight: 900;
  box-shadow: 0 18rpx 36rpx rgba(18, 63, 72, 0.22);
}

.primary-action::after { border: 0; }

.bottom-note {
  margin-top: 24rpx;
  color: #74817f;
  font-size: 25rpx;
  line-height: 1.55;
  text-align: center;
}
</style>
