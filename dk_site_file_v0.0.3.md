{
  "data_transfer":{
    "data_format": str(zrxp)
    "send_data_ftp": boolean
    "send_image_ftp": boolean
    "send_video_ftp": boolean
    "ftp_data": [str(address), str(usr), str(pwd), str(subfolder)]
    "ftp_image": [str(address), str(usr), str(pwd), str(subfolder)]
    "ftp_video": [str(address), str(usr), str(pwd), str(subfolder)]
    "send_to_discharge": boolean
    "send_data_period": int() seconds
    "send_image_period": int() seconds
    "send_video_period": int() seconds
    "ring_memory_period": int() days
    }
  "discharge_curve": {
    "type": "cubic",
    "parameters": [cubic, quadratic, linear, constant]
  },
  "latitude": float()
  "longitude": float()
  "measurement_interval": int() seconds 		
  "path_wf": "/path/to/working_folder"
  "plausibility":{
     "velocity_max": float() (m/s)
     "distance": float() (%) how far can be the calculated discharge from the rating curve for a given h
  "profile": {
    "free_params": [float(y1),..., float(yn), float(z1),... , float(zn)]
    "roughness": float()
    "type": "FREE"
    }
  "site_id":{
    "discharge_id": int()
    "discharge_keeper_id": str()
    "name": str()
    }
  "type": 1 (1=discharge station)
  "version": str(0.0.1) 
  }
  {
  "camera_calibration": {
    "position": [float(x), float(y), float(z)] (meters)
    "omega":[float(ang_x), float(ang_y), float(ang_z)], (radians)
    "focal_length": float() (meters)
    "distortion": [float(k1), float(k2)] (meters)
    "px_scale": float()  (meters)
    }
  "camera_folder": "path/to/folder/where/camera/saves/videos"
  "camera_information": str("ip,usr,pwd,camera_type")
  "fps": float() 
  "image_resolution": [int(i), int(j)] (height, width)
  "markers_coordinates_image": [float(i1),... , float(in), float(j1),... , float(jn)] (pixels)
  "markers_coordinates_world": [float(x1),... , float(xn), float(y1),... , float(yn), float(z1),...float(zn)] (meters)
  "markers_descriptors": {
    "scaling": 0
    } 
  "movie_length": float() (seconds)
  "parameters": [
    "calibration": {
      "correct_distortion": boolean (True: correct distortion)
      "distortion": [float(k1), float(k2)] (value to be used if correct_distortion set to True)
      "position": [float(x), float(y), float(z)] (meters, measured camera position)
      "orientation": [float(ang_x), float(ang_y), float(ang_z)] (radians, measured camera orientation)
      "omega_boundaries": {
          "omega_x": [float(start_omega_x), float(min_omega_x), float(max_omega_x)],
          "omega_y": [float(start_omega_y), float(min_omega_y), float(max_omega_y)],
          "omega_z": [float(start_omega_z), float(min_omega_z), float(max_omega_z)]
           }
      "use_position": boolean
      "use_orientation": boolean
      "use_distortion": boolean (False: k1, k2 are estimated using "distortion_boundaries", True: use values in "distortion")
      "pixel_scale": float() (meters)
      "distortion_boundaries":{
         "k1":[float(start_k1), float(min_K1), float(max_K1)],
         "k2":[float(start_k2), float(min_K1), float(max_K2)]
      }
      "focal_boundaries":[float(start), float(min), float(max)] (meters)
      }
    "level": {
      "use_flow": boolean
      "use_integration": booelan
      "use_gradient": boolean
      "use_texture": boolean
      "use_mirror": boolean
      "x_boundaries": [float(min), float(max)] (meters)
      "z_boundaries": [float(min), float(max)] (meters)
      "dx": float() (meters)
      "dy": float() (meters)
      "filter_width": int()
      "roi_mirror": [float(x1),..., float(x4), float(y1),..., float(y4), float(z1),..., float(z4)] (meters)
      }
    "rotate": int()	(0=no rotation, -1=90o clockwise, 1=90o anti-clockwise, 2=180o)
    "velocity": {
      "win_size": [int(i), int(j)] (pixels)
      "win_offset": [int(i), int(j)] (pixels)
      "s2n": float()
      "apply_stack": boolean
      "apply_filter": boolean
      "weak_signal": boolean
      "exposure_time": int()
      "num_frames": int()
      "roi_velocity": [float(i1), ..., float(in), float(j1),..., float(jn)]
      }
     ]
    "pos_name": str() (camera postion name)
    "type": int() (1=level, 2=velocity, 3=both)
    "video_name": "/path/to/video/being/processed"
  }