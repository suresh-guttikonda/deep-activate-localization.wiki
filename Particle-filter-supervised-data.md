#### iGibson supervised data
1. Collect train data using obstacle avoidance agent. Note: for training episode length of 25 steps (as hack we use 25*6=150, same action is repeated 6 times) is enough, so change max_step & max_collisions_allowed accordingly in input config_file.
   ```
      <root_folder>$ cd deep-activate-localization/src/rl_agents
      <root_folder>/deep-activate-localization/src/rl_agents$ mkdir -p ./Rs_data/train
      <root_folder>/deep-activate-localization/src/rl_agents$ python -u supervised_data.py \
         --filename=./Rs_data/train/Rs0_floor0.tfrecord \
         --scene_id='Rs' \
         --agent='avoid_agent' \
         --num_records=5 \
         --custom_output='rgb_obs','depth_obs','occupancy_grid','obstacle_obs' \
         --config_file=./configs/locobot_pfnet_nav.yaml \
         --env_mode='headless' \
         --gpu_num=0 \
         --init_env_pfnet=False \
         --seed=90
    ```
2. Visualize collected data: a sample rgb/depth image and robot's trajectory *.png will be saved.
   ```
      <root_folder>$ cd deep-activate-localization/src/rl_agents
      <root_folder>/deep-activate-localization/src/rl_agents$ python -u display_pfnet_data.py \
         --root_dir=./run1 \
         --pfnet_loadpath='' \
         --tfrecordpath=./Rs_data \
         --obs_mode='rgb-depth' \
         --num_train_samples=5 \
         --batch_size=1 \
         --s_buffer_size=50 \
         --init_particles_distr='gaussian' \
         --init_particles_std '0.2' '0.523599' \
         --particles_range=100 \
         --num_particles=30 \
         --transition_std '0.04' '0.0872665' \
         --resample=false \
         --alpha_resample_ratio=0.5 \
         --global_map_size '100' '100' '1' \
         --window_scaler=1.0 \
         --config_file=./configs/locobot_pfnet_nav.yaml \
         --device_idx=0 \
         --seed=42
    ```

#### Hourse3d supervised data
1. download data directly from official repository [refer](https://github.com/AdaCompNUS/pfnet#dataset)
2. Visualize data: a sample rgb/depth image and robot's trajectory *.png will be saved.
   ```
      <root_folder>$ cd deep-activate-localization/src/rl_agents/pfnetwork
      <root_folder>/deep-activate-localization/src/rl_agents/pfnetwork$ python -u display_data.py \
         --testfiles './house3d_data/eval/valid.tfrecords' \
         --obs_mode='rgb-depth' \
         --init_particles_distr='tracking' \
         --init_particles_std '0.15' '0.523599' \
         --trajlen=24 \
         --num_particles=30 \
         --transition_std '0.' '0.' \
         --resample=false \
         --batch_size=8 \
         --gpu_num=0 \
         --seed=42
    ```