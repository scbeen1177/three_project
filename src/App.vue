<template>
  <div ref="canvasContainer" class="viewer"></div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import * as THREE from 'three'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js'

const canvasContainer = ref(null)

onMounted(() => {
  const scene = new THREE.Scene()

  const camera = new THREE.PerspectiveCamera(
    60,
    canvasContainer.value.clientWidth / canvasContainer.value.clientHeight,
    0.1,
    1000,
  )
  camera.position.set(0, 2, 5)

  const renderer = new THREE.WebGLRenderer({ antialias: true })
  renderer.setSize(canvasContainer.value.clientWidth, canvasContainer.value.clientHeight)
  canvasContainer.value.appendChild(renderer.domElement)

  // 조명
  const hemiLight = new THREE.HemisphereLight(0xffffff, 0x444444, 1)
  scene.add(hemiLight)

  const dirLight = new THREE.DirectionalLight(0xffffff, 1)
  dirLight.position.set(5, 10, 7)
  scene.add(dirLight)

  const dirLight2 = new THREE.DirectionalLight(0xffffff, 0.5)
  dirLight2.position.set(-5, 5, -5)
  scene.add(dirLight2)

  // OrbitControls
  const controls = new OrbitControls(camera, renderer.domElement)
  controls.enableDamping = true

  // GLTF 로더
  const loader = new GLTFLoader()
  const models = [{ url: '/models/entity(1).glb', position: new THREE.Vector3(0, 0, 0) }]

  const hoverColor = new THREE.Color(0xff0000)
  const originalColors = new Map() // UUID 기준 원래 색상 저장

  models.forEach(({ url, position }) => {
    loader.load(
      url,
      (gltf) => {
        const model = gltf.scene
        model.position.copy(position)

        // 모든 Mesh 순회
        model.traverse((child) => {
          if (child.isMesh && child.material) {
            // 원본 색상 저장
            originalColors.set(child.uuid, child.material.color.clone())

            // material 복제 → 다른 Mesh와 독립
            child.material = child.material.clone()
          }
        })

        scene.add(model)
      },
      undefined,
      (error) => console.error('GLTF Load Error:', error),
    )
  })

  // Raycaster
  const raycaster = new THREE.Raycaster()
  const mouse = new THREE.Vector2()
  let lastHovered = null

  window.addEventListener('mousemove', (event) => {
    mouse.x = (event.clientX / window.innerWidth) * 2 - 1
    mouse.y = -(event.clientY / window.innerHeight) * 2 + 1
  })

  // 리사이즈 대응
  window.addEventListener('resize', () => {
    camera.aspect = canvasContainer.value.clientWidth / canvasContainer.value.clientHeight
    camera.updateProjectionMatrix()
    renderer.setSize(canvasContainer.value.clientWidth, canvasContainer.value.clientHeight)
  })

  // 렌더링 루프
  const animate = () => {
    requestAnimationFrame(animate)
    controls.update()

    raycaster.setFromCamera(mouse, camera)
    const intersects = raycaster.intersectObjects(scene.children, true)

    // 이전 hover 초기화
    if (lastHovered && lastHovered.isMesh) {
      const original = originalColors.get(lastHovered.uuid)
      if (original) lastHovered.material.color.copy(original)
    }

    // 새로 hover된 Mesh 색상 변경
    if (intersects.length > 0) {
      const obj = intersects[0].object
      if (obj.isMesh && obj.material) {
        obj.material.color.copy(hoverColor)
        lastHovered = obj
      }
    } else {
      lastHovered = null
    }

    renderer.render(scene, camera)
  }

  animate()
})
</script>

<style>
.viewer {
  width: 100%;
  height: 100vh;
  overflow: hidden;
}
</style>
