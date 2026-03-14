<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>3D Gesture - I LOVE YOU</title>
    <style>
        body { margin: 0; overflow: hidden; background: #000; cursor: none; }
        #webcam { position: absolute; bottom: 10px; right: 10px; width: 100px; height: 75px; border-radius: 50%; opacity: 0.2; transform: scaleX(-1); filter: grayscale(1); }
        #start-overlay { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: #000; display: flex; justify-content: center; align-items: center; z-index: 100; cursor: pointer; color: #555; font-family: sans-serif; letter-spacing: 5px; font-size: 14px; text-transform: uppercase; }
    </style>
</head>
<body>

<div id="start-overlay" onclick="startApp()">KLIK UNTUK MULAI</div>
<video id="webcam" autoplay playsinline></video>

<script src="https://cdn.jsdelivr.net"></script>
<script src="https://cdn.jsdelivr.net"></script>

<script type="importmap">
{
    "imports": {
        "three": "https://unpkg.com",
        "three/addons/": "https://unpkg.com"
    }
}
</script>

<script type="module">
import * as THREE from 'three';
import { FontLoader } from 'three/addons/loaders/FontLoader.js';
import { TextGeometry } from 'three/addons/geometries/TextGeometry.js';

let scene, camera, renderer, particles, targetArray, textPoints = [];
const particleCount = 12000;

function init() {
    scene = new THREE.Scene();
    camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
    renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    document.body.appendChild(renderer.domElement);
    camera.position.z = 20;

    const geometry = new THREE.BufferGeometry();
    const posArray = new Float32Array(particleCount * 3);
    targetArray = new Float32Array(particleCount * 3);
    
    for(let i=0; i<particleCount*3; i++) {
        posArray[i] = (Math.random()-0.5)*100;
        targetArray[i] = posArray[i];
    }
    
    geometry.setAttribute('position', new THREE.BufferAttribute(posArray, 3));
    const material = new THREE.PointsMaterial({ 
        size: 0.08, 
        transparent: true, 
        blending: THREE.AdditiveBlending, 
        color: 0x0088ff 
    });
    particles = new THREE.Points(geometry, material);
    scene.add(particles);

    // Memuat Font dengan teks baru "I LOVE YOU"
    new FontLoader().load('https://threejs.org', (font) => {
        const textGeo = new TextGeometry('I LOVE YOU', { font: font, size: 3.5, height: 0.1, curveSegments: 10 });
        textGeo.center();
        const pts = textGeo.getAttribute('position').array;
        for(let i=0; i<particleCount*3; i+=3) {
            const pIdx = i % pts.length;
            textPoints[i] = pts[pIdx] + (Math.random()-0.5)*0.2;
            textPoints[i+1] = pts[pIdx+1] + (Math.random()-0.5)*0.2;
            textPoints[i+2] = pts[pIdx+2] + (Math.random()-0.5)*0.2;
        }
    });

    animate();
}

window.startApp = function() {
    document.getElementById('start-overlay').style.display = 'none';
    if (document.documentElement.requestFullscreen) document.documentElement.requestFullscreen();
    init();
    startCamera();
};

function updateShape(type, hexColor) {
    particles.material.color.lerp(new THREE.Color(hexColor), 0.05);
    let idx = 0;
    for (let i = 0; i < particleCount; i++) {
        let x=0, y=0, z=0;
        if (type === 'TEXT' && textPoints.length > 0) {
            x = textPoints[idx]; y = textPoints[idx+1]; z = textPoints[idx+2];
        } else if (type === 'HEART') {
            const t = Math.random() * Math.PI * 2;
            x = 16 * Math.pow(Math.sin(t), 3) / 1.5;
            y = (13 * Math.cos(t) - 5 * Math.cos(2*t) - 2 * Math.cos(3*t) - Math.cos(4*t)) / 1.5;
        } else if (type === 'ORBIT') {
            const r = 16 + Math.random()*2; const t = Math.random() * Math.PI * 2;
            x = r * Math.cos(t); z = r * Math.sin(t);
        } else if (type === 'SATURN') {
            if (Math.random() > 0.45) { 
                const r = 10 + Math.random() * 5; const t = Math.random() * Math.PI * 2;
                x = r * Math.cos(t); z = r * Math.sin(t);
            } else {
                const r = 6.5; const phi = Math.acos(2*Math.random()-1); const th = 2*Math.PI*Math.random();
                x = r*Math.sin(phi)*Math.cos(th); y = r*Math.sin(phi)*Math.sin(th); z = r*Math.cos(phi);
            }
        }
        targetArray[idx++] = x; targetArray[idx++] = y; targetArray[idx++] = z;
    }
}

function startCamera() {
    const hands = new Hands({ locateFile: (f) => `https://cdn.jsdelivr.net{f}` });
    hands.setOptions({ maxNumHands: 1, modelComplexity: 1, minDetectionConfidence: 0.8 });
    hands.onResults(res => {
        if (res.multiHandLandmarks && res.multiHandLandmarks.length > 0) {
            const lm = res.multiHandLandmarks[0];
            const up = (i) => lm[i].y < lm[i-2].y;
            if (up(8) && !up(12) && !up(16)) updateShape('TEXT', 0x0088ff); 
            else if (up(8) && up(12) && !up(16)) updateShape('HEART', 0xff66cc);
            else if (up(8) && up(12) && up(16) && up(20)) updateShape('ORBIT', 0xffff00);
            else if (!up(8) && !up(12)) updateShape('SATURN', 0x00ff00);
        }
    });
    new Camera(document.getElementById('webcam'), {
        onFrame: async () => { await hands.send({image: document.getElementById('webcam')}); },
        width: 640, height: 480
    }).start();
}

function animate() {
    requestAnimationFrame(animate);
    const pos = particles.geometry.attributes.position.array;
    for (let i = 0; i < pos.length; i++) {
        pos[i] += (targetArray[i] - pos[i]) * 0.05; // Kecepatan transisi lembut
    }
    particles.geometry.attributes.position.needsUpdate = true;
    particles.rotation.y += 0.001;
    renderer.render(scene, camera);
}

window.addEventListener('resize', () => {
    camera.aspect = window.innerWidth / window.innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(window.innerWidth, window.innerHeight);
});
</script>
</body>
</html>
