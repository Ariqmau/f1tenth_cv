# sandbox/

Folder eksperimen. Script Python di sini **bukan ROS package** - jalankan langsung dengan `python <file>.py`. Tidak butuh `colcon build`.

## Yang ada di sini

- **`record_frames.py`** - Capture frame dari `/camera/image_raw` ke folder, untuk dataset training (opsional kalau pakai dataset Roboflow yang sudah disiapkan).
- **`test_roboflow_workflow.py`** - Subscribe topic kamera, panggil Roboflow workflow setiap 10 frame, publish bbox ke `/minicv/debug`. Diagnostik Step 1 (opsional).

## Script yang akan kamu coding sendiri

Ikut [docs tutorial](https://github.com/Ariqmau/gladiatos-docs/tree/main/gladiatos-docs/docs-cv/proyek-mini-autonomy), kamu akan bikin script seperti:

- `mini_autonomy_local.py` - gabungan GATE + BRAKE (Step 3-4)
- `gate_only_local.py` - Steering-only test isolated

Reference lengkap di solution repo: [github.com/Ariqmau/f1tenth_cv-solution/tree/main/sandbox](https://github.com/Ariqmau/f1tenth_cv-solution/tree/main/sandbox). Buka **hanya kalau benar-benar mentok**.

## Cara jalankan

Pre-req: venv `cv` sudah ada dengan `--system-site-packages`. Lihat docs setup.

```bash title="Terminal - Step 1 helper (opsional)"
source ~/venvs/cv/bin/activate
pip install inference-sdk
export ROBOFLOW_API_KEY="your_key_here"

cd ~/dev/f1tenth_cv/sandbox
python test_roboflow_workflow.py
```

```bash title="Terminal - capture frame untuk dataset"
ros2 launch TutorialF1tenth cv_practice.launch.py   # terminal lain
ros2 topic pub /cmd_vel geometry_msgs/msg/Twist '{linear: {x: 0.2}}' --rate 5   # terminal lain

cd ~/dev/f1tenth_cv/sandbox
python record_frames.py frames 10     # save tiap 10 frame ke folder frames/
```

Output di `frames/sim_0000.jpg`, `sim_0001.jpg`, dst. Ctrl+C untuk stop.

## Kenapa sandbox, bukan ROS package

Bikin ROS package full = overhead `colcon build`, `package.xml`, `setup.py`, install/source. Untuk script sekali-pakai (rekam dataset, quick test idea), sandbox cocok: edit `.py`, save, jalankan ulang. Iterasi cepat.

Begitu script jadi bagian dari pipeline kontrol mobil yang serius (Step 5), pindahkan ke proper ROS package - lihat [Step 5: Integrasi ke package ROS](https://github.com/Ariqmau/gladiatos-docs/blob/main/gladiatos-docs/docs-cv/proyek-mini-autonomy/fase-e-integrasi-sim.md).
