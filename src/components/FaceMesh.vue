<template>
  <div class="wrapper">
    <div class="container">
      <video ref="videoRef" autoplay playsinline muted></video>
      <canvas ref="threeCanvas" class="overlay"></canvas>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, nextTick } from 'vue'
import * as THREE from 'three'
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js'
import { FaceMesh } from '@mediapipe/face_mesh'

const videoRef = ref(null)
const threeCanvas = ref(null)

onMounted(async () => {
  const video = videoRef.value
  const canvas = threeCanvas.value

  try {
    const stream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: 'user' } })
    video.srcObject = stream
    await video.play()
    await nextTick()
  } catch (err) {
    console.error('摄像头获取失败', err)
    return
  }

  const rect = video.getBoundingClientRect()
  const width = rect.width || 640
  const height = rect.height || 480

  const renderer = new THREE.WebGLRenderer({ canvas, alpha: true, antialias: true })
  renderer.setSize(width, height)
  renderer.setPixelRatio(window.devicePixelRatio)

  const scene = new THREE.Scene()

  const camera = new THREE.PerspectiveCamera(45, width / height, 0.1, 1000)
  camera.position.z = 5

  const light = new THREE.DirectionalLight(0xffffff, 1.5)
  light.position.set(0, 0, 5)
  scene.add(light)
  scene.add(new THREE.AmbientLight(0xffffff, 1.5))

  const wrapper = new THREE.Object3D()
  scene.add(wrapper)

  let pigModel = null
  const loader = new GLTFLoader()
  loader.load('/pigmask.glb', (gltf) => {
    pigModel = gltf.scene
    pigModel.scale.set(2.2, 2.2, 2.2)
    pigModel.rotation.y = Math.PI / 2
    wrapper.add(pigModel)
  }, undefined, (err) => console.error('GLB加载失败', err))

  const faceMesh = new FaceMesh({
    locateFile: (file) => `https://cdn.jsdelivr.net/npm/@mediapipe/face_mesh/${file}`
  })
  faceMesh.setOptions({
    maxNumFaces: 1,
    refineLandmarks: true,
    minDetectionConfidence: 0.5,
    minTrackingConfidence: 0.5
  })

  faceMesh.onResults((results) => {
    if (!results.multiFaceLandmarks?.length || !pigModel) return
    const nose = results.multiFaceLandmarks[0][1]
    wrapper.position.set(
      (nose.x - 0.5) * 2,
      -(nose.y - 0.5) * 2,
      0
    )
  })

  const animate = async () => {
    await faceMesh.send({ image: video })
    renderer.render(scene, camera)
    requestAnimationFrame(animate)
  }
  animate()

  window.addEventListener('resize', () => {
    const rect = video.getBoundingClientRect()
    const w = rect.width || 640
    const h = rect.height || 480
    renderer.setSize(w, h)
    camera.aspect = w / h
    camera.updateProjectionMatrix()
  })
})
</script>

<style scoped>
/* 最底层黑色背景，屏幕全屏 */
html, body {
  margin: 0;
  padding: 0;
  width: 100%;
  height: 100%;
  overflow: hidden; /* 禁止滚动条 */
  background-color: black; /* 最底层黑色 */
}

.wrapper {
  width: 100%;
  height: 100%;
  max-width: 100vw;   /* 防止超出body */
  max-height: 100vh;  /* 防止超出body */
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: black;
}

/* 视频 + canvas 居中 */
.container {
  position: relative;
  width: 640px;
  height: 480px;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: black; /* video底下黑色 */
}

video {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  background: transparent; /* video透明叠加 */
}

.overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  background: transparent; /* canvas透明 */
}
</style>




