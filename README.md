# ML_movie

Korean movie audience prediction project (2010s). This repo contains the training/test data, a notebook (`영화.ipynb`), and a submission file template.

## Files
- `train.csv`: training data (includes `box_off_num` target)
- `test.csv`: test data (no target)
- `submission.csv`: submission format
- `영화.ipynb`: analysis & modeling notebook
- `ppt/`: slide assets

## Data columns
- `title`: 영화 제목
- `distributor`: 배급사
- `genre`: 장르
- `release_time`: 개봉일
- `time`: 상영시간(분)
- `screening_rat`: 상영등급
- `director`: 감독이름
- `dir_prev_bfnum`: 감독 이전 참여작 평균 관객수(관객수 알려진 영화만)
- `dir_prev_num`: 감독 이전 참여작 수(관객수 알려진 영화만)
- `num_staff`: 스텝 수
- `num_actor`: 주연 배우 수
- `box_off_num`: 관객수(타깃, train에만 있음)

## How to use
1. Open `영화.ipynb`
2. Run cells top to bottom for EDA → preprocessing → modeling
3. `submission.csv` format: `title`, `box_off_num`

## Notes
- This repo uses simple feature engineering and gradient boosting for baselines.
- Update `submission.csv` with your predictions before 제출.
