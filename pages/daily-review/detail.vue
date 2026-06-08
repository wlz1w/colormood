<template>
  <view class="guide-page">
    <view class="color-river" aria-hidden="true">
      <view class="river-layer river-one"></view>
      <view class="river-layer river-two"></view>
      <view class="river-layer river-three"></view>
    </view>

    <view class="page-content">
      <view class="topbar">
        <text class="date-text">{{ todayText }}</text>
        <view class="music-pill" @tap="toggleMusic">
          <text class="music-dot" :class="{ playing: isMusicPlaying }"></text>
          <text class="music-text">{{ isMusicPlaying ? '舒缓音乐播放中' : '轻点播放音乐' }}</text>
        </view>
      </view>

      <view class="hero">
        <text class="eyebrow">详细回顾</text>
        <text class="title">请闭上眼睛。</text>
        <text class="desc">回想最好、最坏的一件事及今天整体的颜色。</text>
      </view>

      <view class="timer-zone">
        <view class="timer-ring">
          <view class="timer-inner">
            <text class="timer-number">{{ secondsLeft }}</text>
            <text class="timer-unit">秒</text>
          </view>
        </view>
        <text class="timer-copy">沉浸回溯，脑海中那个最直观的颜色是？</text>
      </view>

      <view class="hint-card">
        <text class="hint-title">慢慢想三个颜色</text>
        <text class="hint-text">最好的一件事、最坏的一件事，以及今天整体留下的颜色。</text>
      </view>

      <button class="primary-action" @tap="goDetailForm">
        {{ secondsLeft === 0 ? '回顾好了' : '我已经想好了' }}
      </button>

      <text class="bottom-note">不用找到标准答案，只要把第一种感觉带到下一页。</text>
    </view>
  </view>
</template>

<script>
export default {
  name: 'DetailedReviewGuide',
  data() {
    return {
      todayText: '6月8日 周一',
      secondsLeft: 30,
      timer: null,
      audio: null,
      isMusicPlaying: false
    }
  },
  onLoad() {
    this.todayText = this.formatToday()
    this.startTimer()
    this.setupAudio()
  },
  onUnload() {
    this.clearTimer()
    this.destroyAudio()
  },
  methods: {
    formatToday() {
      const date = new Date()
      const weekdays = ['周日', '周一', '周二', '周三', '周四', '周五', '周六']
      return `${date.getMonth() + 1}月${date.getDate()}日 ${weekdays[date.getDay()]}`
    },
    startTimer() {
      this.clearTimer()
      this.secondsLeft = 30
      this.timer = setInterval(() => {
        if (this.secondsLeft <= 1) {
          this.secondsLeft = 0
          this.clearTimer()
          return
        }
        this.secondsLeft -= 1
      }, 1000)
    },
    clearTimer() {
      if (this.timer) {
        clearInterval(this.timer)
        this.timer = null
      }
    },
    setupAudio() {
      this.audio = uni.createInnerAudioContext()
      this.audio.src = '/static/audio/gentle-breeze-piano.mp3'
      this.audio.loop = true
      this.audio.volume = 0.42
      this.audio.autoplay = true
      this.audio.onPlay(() => {
        this.isMusicPlaying = true
      })
      this.audio.onPause(() => {
        this.isMusicPlaying = false
      })
      this.audio.onStop(() => {
        this.isMusicPlaying = false
      })
      this.audio.onError(() => {
        this.isMusicPlaying = false
      })
    },
    toggleMusic() {
      if (!this.audio) return
      if (this.isMusicPlaying) {
        this.audio.pause()
      } else {
        this.audio.play()
      }
    },
    destroyAudio() {
      if (this.audio) {
        this.audio.stop()
        this.audio.destroy()
        this.audio = null
      }
    },
    goDetailForm() {
      uni.navigateTo({
        url: '/pages/daily-review/form'
      })
    }
  }
}
</script>

<style scoped>
.guide-page {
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
  0%,
  100% {
    transform: translateX(-18%);
  }
  50% {
    transform: translateX(2%);
  }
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

.music-pill {
  height: 58rpx;
  padding: 0 20rpx;
  border: 1rpx solid rgba(255, 255, 255, 0.7);
  border-radius: 999rpx;
  display: flex;
  align-items: center;
  gap: 10rpx;
  background: rgba(255, 253, 248, 0.48);
  backdrop-filter: blur(20rpx);
}

.music-dot {
  width: 14rpx;
  height: 14rpx;
  border-radius: 50%;
  background: #b4b0aa;
}

.music-dot.playing {
  background: #79d4d9;
  box-shadow: 0 0 18rpx rgba(121, 212, 217, 0.8);
}

.music-text {
  color: #5f7778;
  font-size: 23rpx;
}

.hero {
  margin-top: 72rpx;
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
  font-size: 56rpx;
  line-height: 1.18;
  font-weight: 900;
  letter-spacing: 0;
}

.desc {
  margin-top: 22rpx;
  color: #5f6f6e;
  font-size: 29rpx;
  line-height: 1.65;
}

.timer-zone {
  margin-top: 76rpx;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.timer-ring {
  width: 318rpx;
  height: 318rpx;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  background:
    radial-gradient(circle, rgba(255, 253, 248, 0.98) 0 54%, transparent 55%),
    conic-gradient(#79d4d9, #f2c75d, #f2796f, #9b80d9, #79d4d9);
  box-shadow: 0 24rpx 70rpx rgba(43, 54, 56, 0.12);
  animation: ringBreathe 4.8s ease-in-out infinite;
}

@keyframes ringBreathe {
  0%,
  100% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.035);
  }
}

.timer-inner {
  width: 224rpx;
  height: 224rpx;
  border-radius: 50%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: rgba(255, 253, 248, 0.94);
  border: 1rpx solid rgba(176, 218, 220, 0.46);
}

.timer-number {
  color: #123f48;
  font-size: 82rpx;
  font-weight: 900;
  line-height: 1;
}

.timer-unit {
  margin-top: 8rpx;
  color: #74817f;
  font-size: 24rpx;
}

.timer-copy {
  margin-top: 34rpx;
  color: #5f6f6e;
  font-size: 29rpx;
  line-height: 1.62;
  text-align: center;
}

.hint-card {
  margin-top: 54rpx;
  padding: 28rpx;
  border: 1rpx solid rgba(176, 218, 220, 0.5);
  border-radius: 34rpx;
  display: flex;
  flex-direction: column;
  background: rgba(255, 253, 248, 0.74);
  backdrop-filter: blur(24rpx);
  box-shadow: 0 18rpx 42rpx rgba(43, 54, 56, 0.08);
}

.hint-title {
  color: #123f48;
  font-size: 31rpx;
  font-weight: 900;
}

.hint-text {
  margin-top: 10rpx;
  color: #667575;
  font-size: 26rpx;
  line-height: 1.55;
}

.primary-action {
  height: 104rpx;
  margin-top: 36rpx;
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

.primary-action::after {
  border: 0;
}

.bottom-note {
  margin-top: 26rpx;
  color: #74817f;
  font-size: 25rpx;
  line-height: 1.55;
  text-align: center;
}
</style>
