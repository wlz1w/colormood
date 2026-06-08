<template>
  <view class="read-page">
    <view class="color-river" aria-hidden="true">
      <view class="river-layer river-one"></view>
      <view class="river-layer river-two"></view>
      <view class="river-layer river-three"></view>
    </view>

    <view class="page-content">
      <view class="topbar">
        <text class="date-text">事件到颜色</text>
        <text class="mode-pill">只选色系</text>
      </view>

      <view class="hero">
        <text class="eyebrow">询问页 1</text>
        <text class="title">这些事件，更接近哪一种颜色？</text>
        <text class="desc">先不用精确到深浅，只选择直觉上的主色系。</text>
      </view>

      <view class="question-list">
        <view v-for="item in eventGroups" :key="item.key" class="question-card">
          <view class="question-head">
            <text class="question-title">{{ item.title }}</text>
            <text class="question-desc">{{ item.desc }}</text>
          </view>
          <view class="color-row">
            <view
              v-for="color in colorFamilies"
              :key="`${item.key}-${color.key}`"
              class="color-chip"
              :class="{ active: answers[item.key] === color.key }"
              @tap="selectColor(item.key, color.key)"
            >
              <text class="color-dot" :style="{ background: color.value }"></text>
              <text class="color-name">{{ color.name }}</text>
            </view>
          </view>
        </view>
      </view>

      <button class="primary-action" @tap="nextStep">下一步</button>
      <text class="bottom-note">这一步只是粗读，之后每日评估会有更细的色板。</text>
    </view>
  </view>
</template>

<script>
export default {
  name: 'EventToColor',
  data() {
    return {
      answers: {},
      eventGroups: [
        { key: 'stimulus', title: '刺激类', desc: '冲突、压力' },
        { key: 'relax', title: '松弛类', desc: '休息、舒缓爱好' },
        { key: 'energy', title: '能量类', desc: '新进展、新成就' },
        { key: 'steady', title: '踏实类', desc: '劳动、整理' },
        { key: 'numb', title: '麻木类', desc: '重复机械的事情、无聊的事情' }
      ],
      colorFamilies: [
        { key: 'red', name: '红', value: '#f2796f' },
        { key: 'blue', name: '蓝', value: '#82b8ec' },
        { key: 'yellow', name: '黄', value: '#f2c75d' },
        { key: 'green', name: '绿', value: '#63bd9d' },
        { key: 'purple', name: '紫', value: '#9b80d9' },
        { key: 'gray', name: '灰', value: '#a9a39b' }
      ]
    }
  },
  methods: {
    selectColor(groupKey, colorKey) {
      this.answers = {
        ...this.answers,
        [groupKey]: colorKey
      }
    },
    nextStep() {
      uni.setStorageSync('eventToColorAnswers', this.answers)
      uni.navigateTo({
        url: '/pages/color-reading/color-to-event'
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

.river-one {
  top: 40rpx;
  background: linear-gradient(90deg, #79d4d9, #82b8ec, #f2c75d, #79d4d9);
}

.river-two {
  top: 150rpx;
  background: linear-gradient(90deg, #f2c75d, #f2796f, #9b80d9, #f2c75d);
  animation-duration: 15s;
  animation-delay: -3s;
  opacity: 0.68;
}

.river-three {
  top: 250rpx;
  background: linear-gradient(90deg, #63bd9d, #79d4d9, #f6a799, #63bd9d);
  animation-duration: 18s;
  animation-delay: -7s;
  opacity: 0.54;
}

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

.question-list {
  margin-top: 34rpx;
  display: flex;
  flex-direction: column;
  gap: 20rpx;
}

.question-card {
  padding: 22rpx 24rpx;
  border: 1rpx solid rgba(176, 218, 220, 0.5);
  border-radius: 32rpx;
  background: rgba(255, 253, 248, 0.8);
  backdrop-filter: blur(20rpx);
  box-shadow: 0 14rpx 34rpx rgba(43, 54, 56, 0.08);
}

.question-head {
  display: flex;
  flex-direction: column;
}

.question-title {
  color: #123f48;
  font-size: 31rpx;
  font-weight: 900;
}

.question-desc {
  margin-top: 6rpx;
  color: #667575;
  font-size: 24rpx;
  line-height: 1.45;
}

.color-row {
  margin-top: 18rpx;
  display: flex;
  flex-wrap: wrap;
  gap: 14rpx;
}

.color-chip {
  height: 56rpx;
  padding: 0 16rpx;
  border-radius: 999rpx;
  display: flex;
  align-items: center;
  gap: 8rpx;
  background: rgba(255, 253, 248, 0.74);
  border: 2rpx solid rgba(176, 218, 220, 0.34);
}

.color-chip.active {
  border-color: #123f48;
  background: rgba(233, 249, 250, 0.9);
}

.color-dot {
  width: 24rpx;
  height: 24rpx;
  border-radius: 50%;
}

.color-name {
  color: #123f48;
  font-size: 23rpx;
  font-weight: 800;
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
