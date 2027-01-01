# Split Inference Vision from Roll Vision

Still interpretation and live settling use different methods. Training and offline evaluation need the still interpretation path, including Tray Detection, without owning a camera. The Dice Machine therefore uses Inference Vision for one-still interpretation and leaves motion, settling, and later camera gestures to Roll Vision in the Roll Controller. The Roll Controller always owns the camera and imaging lights, because those live frames stay in process.
