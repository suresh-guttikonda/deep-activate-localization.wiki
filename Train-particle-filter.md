#### Steps to train pfnet for iGibson
1. Once required train, eval and test data is collected, train particle filter for igibson data as follows. Refer section [igibson-supervised-data](https://github.com/suresh-guttikonda/deep-activate-localization/wiki/Particle-filter-supervised-data#igibson-supervised-data)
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
2. Test trained particle filter for igibson data as follows (for tracking).
   ```
      <root_folder>$ cd deep-activate-localization/src/rl_agents
      <root_folder>/deep-activate-localization/src/rl_agents$ python -u test_pfnet.py \
         --root_dir=./rgbd_test \
         --pfnet_loadpath=./Rs_rgb_depth/eval/chks/checkpoint_41_0.058/pfnet_checkpoint \
         --obs_mode='rgb-depth' \
         --num_eval_samples=480 \
         --testfiles=./Rs_data/test/Rs90_5h_100.tfrecord \
         --batch_size=1 \
         --custom_output 'rgb_obs' 'depth_obs' 'likelihood_map' \
         --init_particles_distr='gaussian' \
         --init_particles_std '0.15' '0.523599' \
         --particles_range=100 \
         --num_particles=300 \
         --transition_std '0.' '0.' \
         --resample=false \
         --alpha_resample_ratio=1.0 \
         --global_map_size '400' '400' '1' \
         --window_scaler=8.0 \
         --config_file=./configs/locobot_pfnet_nav.yaml \
         --device_idx=1 \
         --seed=15
    ```

#### Steps to train pfnet for House3d
1. Train particle filter for house3d data as follows. Refer section [hourse3d-supervised-data](https://github.com/suresh-guttikonda/deep-activate-localization/wiki/Particle-filter-supervised-data#hourse3d-supervised-data)
   ```
      <root_folder>$ cd deep-activate-localization/src/rl_agents/pfnetwork
      <root_folder>/deep-activate-localization/src/rl_agents/pfnetwork$ python -u train.py \
         --logpath='rgb_depth' \
         --trainfiles './house3d_data/train/train-001.tfrecords' \
         --evalfiles './house3d_data/eval/valid.tfrecords' \
         --num_train_samples=7500 \
         --num_eval_samples=816 \
         --obs_mode='rgb-depth' \
         --init_particles_distr='tracking' \
         --init_particles_std '0.15' '0.523599' \
         --trajlen=24 \
         --num_particles=30 \
         --transition_std '0.' '0.' \
         --resample=false \
         --batch_size=6 \
         --learningrate=1e-4 \
         --epochs=100 \
         --gpu_num=1 \
         --seed=42
   ```
2. Test trained particle filter for house3d data as follows (for tracking).
   ```
      <root_folder>$ cd deep-activate-localization/src/rl_agents/pfnetwork
      <root_folder>/deep-activate-localization/src/rl_agents/pfnetwork$ python -u test.py \
         --logpath='house3d_rgb_depth' \
         --testfiles './house3d_data/test/test.tfrecords' \
         --num_test_samples=816 \
         --obs_mode='rgb-depth' \
         --load='./house3d_rgb_depth/run_20210908-205532/eval/chks/checkpoint_24_0.248/pfnet_checkpoint' \
         --init_particles_distr='tracking' \
         --init_particles_std '0.3' '0.523599' \
         --trajlen=24 \
         --num_particles=300 \
         --transition_std '0.' '0.' \
         --resample=false \
         --batch_size=1 \
         --learningrate=1e-4 \
         --epochs=1 \
         --gpu_num=1 \
         --seed=100
   ```