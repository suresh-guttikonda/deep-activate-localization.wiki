#### Steps to train pfnet for iGibson
1. Once required train, eval and test data is collected, train particle filter for igibson data as follows.
   ```
      <root_folder>$ cd deep-activate-localization/src/rl_agents
      <root_folder>/deep-activate-localization/src/rl_agents$ python -u train_pfnet.py \
         --root_dir=./Rs_rgb_depth \
         --tfrecordpath=./Rs_data \
         --epochs=50 \
         --obs_mode='rgb-depth' \
         --num_train_samples=3960 \
         --num_eval_samples=480 \
         --batch_size=12 \
         --s_buffer_size=500 \
         --pfnet_loadpath='' \
         --learning_rate=1e-4 \
         --init_particles_distr='gaussian' \
         --init_particles_std '0.15' '0.523599' \
         --particles_range=100 \
         --num_particles=30 \
         --transition_std '0.' '0.' \
         --resample=false \
         --alpha_resample_ratio=1.0 \
         --global_map_size '400' '400' '1' \
         --window_scaler=8.0 \
         --config_file=./configs/locobot_pfnet_nav.yaml \
         --device_idx=3 \
         --multiple_gpus=false \
         --seed=42
    ```