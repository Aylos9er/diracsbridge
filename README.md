# diracsbridge

import React, { useState, useEffect, useRef } from 'react';
import * as THREE from 'three';
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls';
import { createNoise3D } from 'simplex-noise';

// Tailwind CSS is assumed to be available
// This is the combined blueprint for the Aylos9er engine
// It integrates 3D cellular automata, a 2D projection bridge,
// and a 3D reconstruction bridge.

// --- Engine Configuration ---
const GRID_SIZE = 16; // 16x16x16 voxel grid
const VOXEL_SIZE = 1;
const CA_SPEED = 200; // Milliseconds per cellular automata update

// --- Helper Functions ---
const getNeighborCount = (grid, x, y, z) => {
    let count = 0;
    for (let i = -1; i <= 1; i++) {
        for (let j = -1; j <= 1; j++) {
            for (let k = -1; k <= 1; k++) {
                if (i === 0 && j === 0 && k === 0) continue;
                const nx = x + i;
                const ny = y + j;
                const nz = z + k;

                if (nx >= 0 && nx < GRID_SIZE && ny >= 0 && ny < GRID_SIZE && nz >= 0 && nz < GRID_SIZE) {
                    if (grid[nx][ny][nz] > 0) {
                        count++;
                    }
                }
            }
        }
    }
    return count;
};

// A color mapping function based on a state (0-15)
const getColor = (state) => {
    const hue = state * 20;
    const saturation = 100;
    const lightness = state > 0 ? 50 : 0;
    return new THREE.Color(`hsl(${hue}, ${saturation}%, ${lightness}%)`);
};

// --- Main App Component ---
export default function App() {
    const mountRef = useRef(null);
    const sceneRef = useRef(null);
    const rendererRef = useRef(null);
    const controlsRef = useRef(null);
    const [running, setRunning] = useState(true);
    const [mode, setMode] = useState('3D'); // '3D', '2D', '3D_reconstructed'
    const [grid, setGrid] = useState(() => {
        // Initialize a random 3D grid
        const newGrid = Array.from({ length: GRID_SIZE }, () =>
            Array.from({ length: GRID_SIZE }, () =>
                Array.from({ length: GRID_SIZE }, () => (Math.random() > 0.5 ? 1 : 0))
            )
        );
        return newGrid;
    });

    const [flatGrid, setFlatGrid] = useState(
        Array.from({ length: GRID_SIZE }, () => Array.from({ length: GRID_SIZE }, () => 0))
    );

    // Three.js setup
    useEffect(() => {
        const currentMount = mountRef.current;
        if (!currentMount) return;

        // Scene setup
        const scene = new THREE.Scene();
        sceneRef.current = scene;

        // Camera setup
        const camera = new THREE.PerspectiveCamera(75, currentMount.clientWidth / currentMount.clientHeight, 0.1, 1000);
        camera.position.set(GRID_SIZE * VOXEL_SIZE, GRID_SIZE * VOXEL_SIZE, GRID_SIZE * VOXEL_SIZE);

        // Renderer setup
        const renderer = new THREE.WebGLRenderer({ antialias: true });
        renderer.setSize(currentMount.clientWidth, currentMount.clientHeight);
        renderer.setClearColor(0x1a1a1a);
        currentMount.appendChild(renderer.domElement);
        rendererRef.current = renderer;

        // Controls
        const controls = new OrbitControls(camera, renderer.domElement);
        controls.enableDamping = true;
        controls.dampingFactor = 0.05;
        controlsRef.current = controls;

        // Ambient Light
        const ambientLight = new THREE.AmbientLight(0xffffff, 0.5);
        scene.add(ambientLight);

        // Directional Light
        const directionalLight = new THREE.DirectionalLight(0xffffff, 0.5);
        directionalLight.position.set(GRID_SIZE, GRID_SIZE, GRID_SIZE).normalize();
        scene.add(directionalLight);

        // Handle window resize
        const onResize = () => {
            camera.aspect = currentMount.clientWidth / currentMount.clientHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(currentMount.clientWidth, currentMount.clientHeight);
        };
        window.addEventListener('resize', onResize);

        // Cleanup
        return () => {
            window.removeEventListener('resize', onResize);
            currentMount.removeChild(renderer.domElement);
        };
    }, []);

    // --- Aylos9er Engine Logic: Cellular Automata & Rendering ---
    useEffect(() => {
        if (!running) return;

        let interval;
        const animate = () => {
            if (sceneRef.current && rendererRef.current && controlsRef.current) {
                // Update cellular automata
                const newGrid = Array.from({ length: GRID_SIZE }, () =>
                    Array.from({ length: GRID_SIZE }, () =>
                        Array.from({ length: GRID_SIZE }, () => 0)
                    )
                );

                for (let x = 0; x < GRID_SIZE; x++) {
                    for (let y = 0; y < GRID_SIZE; y++) {
                        for (let z = 0; z < GRID_SIZE; z++) {
                            const neighbors = getNeighborCount(grid, x, y, z);
                            const currentState = grid[x][y][z];
                            // The core recursive modulo rule
                            const newState = (neighbors + currentState) % 16;
                            newGrid[x][y][z] = newState;
                        }
                    }
                }
                setGrid(newGrid);

                // Re-render the scene
                renderScene();
            }
        };
        interval = setInterval(animate, CA_SPEED);

        return () => clearInterval(interval);
    }, [running, grid, mode]);

    // Render the scene based on the current mode and grid state
    const renderScene = () => {
        const scene = sceneRef.current;
        const renderer = rendererRef.current;
        const controls = controlsRef.current;
        if (!scene || !renderer || !controls) return;

        // Clear previous objects
        while (scene.children.length > 0) {
            scene.remove(scene.children[0]);
        }

        const geometry = new THREE.BoxGeometry(VOXEL_SIZE, VOXEL_SIZE, VOXEL_SIZE);
        const material = new THREE.MeshLambertMaterial();
        const startPos = (GRID_SIZE * VOXEL_SIZE) / 2;

        if (mode === '3D' || mode === '3D_reconstructed') {
            for (let x = 0; x < GRID_SIZE; x++) {
                for (let y = 0; y < GRID_SIZE; y++) {
                    for (let z = 0; z < GRID_SIZE; z++) {
                        const state = mode === '3D' ? grid[x][y][z] : reconstructGrid[x][y][z];
                        if (state > 0) {
                            material.color = getColor(state);
                            const voxel = new THREE.Mesh(geometry, material);
                            voxel.position.set(
                                x * VOXEL_SIZE - startPos,
                                y * VOXEL_SIZE - startPos,
                                z * VOXEL_SIZE - startPos
                            );
                            scene.add(voxel);
                        }
                    }
                }
            }
        } else if (mode === '2D') {
            const flatStartPos = (GRID_SIZE * VOXEL_SIZE) / 2;
            for (let x = 0; x < GRID_SIZE; x++) {
                for (let y = 0; y < GRID_SIZE; y++) {
                    const state = flatGrid[x][y];
                    if (state > 0) {
                        material.color = getColor(state);
                        const plane = new THREE.Mesh(new THREE.PlaneGeometry(VOXEL_SIZE, VOXEL_SIZE), material);
                        plane.position.set(x * VOXEL_SIZE - flatStartPos, y * VOXEL_SIZE - flatStartPos, 0);
                        scene.add(plane);
                    }
                }
            }
        }

        controls.update();
        renderer.render(scene, controls.object);
    };

    // --- The Bi-directional Bridge ---

    // The "Down Bridge": 3D to 2D Planar Projection
    const projectTo2D = () => {
        setRunning(false);
        const newFlatGrid = Array.from({ length: GRID_SIZE }, () =>
            Array.from({ length: GRID_SIZE }, () => 0)
        );

        for (let x = 0; x < GRID_SIZE; x++) {
            for (let y = 0; y < GRID_SIZE; y++) {
                let combinedState = 0;
                for (let z = 0; z < GRID_SIZE; z++) {
                    combinedState += grid[x][y][z];
                }
                // Apply a simple 2D modulo rule
                newFlatGrid[x][y] = combinedState % 16;
            }
        }
        setFlatGrid(newFlatGrid);
        setMode('2D');
    };

    // The "Up Bridge": 2D Reconstruction to 3D
    const reconstructFrom2D = () => {
        setRunning(false);
        const reconstructedGrid = Array.from({ length: GRID_SIZE }, () =>
            Array.from({ length: GRID_SIZE }, () =>
                Array.from({ length: GRID_SIZE }, () => 0)
            )
        );

        // A generative reconstruction rule based on recursive modulo
        for (let x = 0; x < GRID_SIZE; x++) {
            for (let y = 0; y < GRID_SIZE; y++) {
                const state2D = flatGrid[x][y];
                // Distribute the 2D state back into 3D, creating a new pattern
                for (let z = 0; z < GRID_SIZE; z++) {
                    // A simple pattern: state depends on the 2D state and its position
                    reconstructedGrid[x][y][z] = (state2D + x + y + z) % 16;
                }
            }
        }
        setGrid(reconstructedGrid);
        setMode('3D');
        // Render the new reconstructed grid immediately
        renderScene();
    };

    // --- KleinBottle Simulation (Post-ploaable mesh) ---
    // This function creates a complex, non-linear mesh based on the final grid state
    const simulateKleinBottleMesh = () => {
        setRunning(false);
        const scene = sceneRef.current;
        if (!scene) return;

        // Clear previous meshes
        while (scene.children.length > 0) {
            scene.remove(scene.children[0]);
        }

        // A new, non-linear mesh geometry
        const geometry = new THREE.BufferGeometry();
        const positions = [];
        const noise3D = createNoise3D();

        const gridSum = grid.flat().flat().reduce((sum, val) => sum + val, 0);

        for (let x = 0; x < GRID_SIZE; x++) {
            for (let y = 0; y < GRID_SIZE; y++) {
                for (let z = 0; z < GRID_SIZE; z++) {
                    if (grid[x][y][z] > 0) {
                        const state = grid[x][y][z];
                        const strength = state / 16;

                        // Create a "Klein bottle" like effect by deforming the voxel positions
                        // The deformation is based on the cellular automata state
                        const ox = (x - GRID_SIZE / 2) * VOXEL_SIZE;
                        const oy = (y - GRID_SIZE / 2) * VOXEL_SIZE;
                        const oz = (z - GRID_SIZE / 2) * VOXEL_SIZE;

                        // Add a complex, chaotic noise displacement
                        const displacementX = noise3D(ox * 0.1, oy * 0.1, oz * 0.1) * strength * 2;
                        const displacementY = noise3D(ox * 0.1, oy * 0.1, oz * 0.1) * strength * 2;
                        const displacementZ = noise3D(ox * 0.1, oy * 0.1, oz * 0.1) * strength * 2;

                        positions.push(ox + displacementX, oy + displacementY, oz + displacementZ);
                    }
                }
            }
        }

        geometry.setAttribute('position', new THREE.Float32BufferAttribute(positions, 3));

        const kleinBottleMaterial = new THREE.PointsMaterial({
            color: 0x8800ff,
            size: 0.5,
            sizeAttenuation: true,
            transparent: true,
            opacity: 0.8,
        });

        const kleinBottleMesh = new THREE.Points(geometry, kleinBottleMaterial);
        scene.add(kleinBottleMesh);
        rendererRef.current.render(scene, sceneRef.current.camera);
    };

    // --- UI Buttons ---
    const renderUI = () => (
        <div className="absolute top-4 left-4 p-4 bg-black bg-opacity-70 text-white rounded-lg shadow-xl z-50 flex flex-col gap-2">
            <h1 className="text-xl font-bold mb-2">Aylos9er Bridge</h1>
            <p className="text-xs text-gray-400">Current Mode: {mode}</p>
            <button
                onClick={() => setRunning(!running)}
                className={`p-2 rounded-full font-bold text-sm transition-colors duration-200 ${running ? 'bg-red-600' : 'bg-green-600'} hover:bg-opacity-80`}
            >
                {running ? 'Pause' : 'Play'}
            </button>
            <button
                onClick={projectTo2D}
                disabled={mode === '2D'}
                className="p-2 rounded-full bg-blue-600 hover:bg-blue-700 disabled:bg-gray-700 text-sm font-bold transition-colors duration-200"
            >
                Down Bridge (3D to 2D)
            </button>
            <button
                onClick={reconstructFrom2D}
                disabled={mode !== '2D'}
                className="p-2 rounded-full bg-purple-600 hover:bg-purple-700 disabled:bg-gray-700 text-sm font-bold transition-colors duration-200"
            >
                Up Bridge (2D to 3D)
            </button>
            <button
                onClick={simulateKleinBottleMesh}
                disabled={mode !== '3D'}
                className="p-2 rounded-full bg-yellow-600 hover:bg-yellow-700 disabled:bg-gray-700 text-sm font-bold transition-colors duration-200"
            >
                KleinBottle Mesh
            </button>
        </div>
    );

    return (
        <div className="w-full h-screen relative bg-black">
            {renderUI()}
            <div ref={mountRef} className="w-full h-full" />
        </div>
    );
}
