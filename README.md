# friendcast

Predicts how likely a friend is to join a plan, based on past invites, and ranks
the best upcoming slots and activities. It only works with friends who opted in.

## Quick start

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
friendcast demo                          # synthetic data for four invented friends
friendcast evaluate --neural             # train on the past, test on the future
friendcast forecast --friend friend_a    # best slots in the next 7 days
pytest
```

## Results on the synthetic demo

Trained on the earliest 75% of invites and tested on the latest 25%:

| | ROC AUC (higher is better) | Brier score (lower is better) |
|---|---|---|
| Logistic regression (default) | 0.851 | 0.154 |
| Neural network (average of 5) | 0.834 | 0.165 |
| Baseline: friend's past join rate | 0.696 | 0.195 |

The demo data has habits built in, so these numbers show that the code can find
patterns that exist. They say nothing about accuracy on real people.

## Using your own data

`data/log.csv`, one row per invite, including the declined ones:

```csv
when,friend,activity,notice_days,joined,group_size,energy
2026-01-10 19:00,riya,food,2,1,4,3
```

`group_size` and `energy` are optional. `energy` (1-5) is the friend's own rating;
leave the column out if they don't share it.

`data/consent.csv`, one row per friend, filled in after they agree:

```csv
friend,consented
riya,yes
```

If the log contains anyone without a `yes`, it is refused. `.gitignore` excludes
`data/` and all CSV files, so real logs stay out of git.

## Psychology factors

| Factor | How it is represented |
|---|---|
| Habit | overall and recent join rates |
| Context | day type, time of day, activity |
| Planning | days of notice |
| Social setting | small group or big group (5+), learned per friend |
| Energy | the friend's own 1-5 rating |

Forecasts assume the friend's typical group size and energy, because future values
are unknown. `evaluate` uses the logged values, so its scores are a little optimistic.

## Pressure or everyday friction?

`friendcast reflect --journal data/journal.csv` summarises a private diary of your
interactions. Log ordinary and good moments too, or the share means nothing.

```csv
when,side,behaviour,repaired
2026-01-10,them,cancelled,1
2026-01-12,me,guilt_trip,0
```

- `side` is `me` or `them`. No names are needed, and both sides are counted.
- `repaired` is 1 if it was acknowledged or put right.
- **Everyday:** kept_plan, helped, asked_favour, said_no, disagreed,
  persuaded_openly, cancelled, late_reply, forgot, snapped
- **Pressure:** guilt_trip, silent_treatment, repeated_after_no, denied_event, lied,
  cut_off_from_others, threat

It reports the pressure share with a 95% range, how many weeks it spans and how
often it was put right. It never labels a person: intent can't be measured from a
diary, and these lists are a plain-language grouping, not a validated scale.

## How it works

- **Features:** weekday or weekend, time of day and activity (each learned per
  friend), days of notice, and overall and recent join rates.
- **Model:** regularised logistic regression, which copes with small datasets.
- **Neural option:** `--neural` tests a small multilayer network with early stopping,
  the approach in chapter 8 of Enrique Garcia Ceja's
  [Behavior Analysis with Machine Learning Using R](https://enriquegit.github.io/behavior-free/deeplearning.html).
- **No leakage:** history features use only earlier invites, and evaluation splits
  by time, not at random.

## Limits

- Expect weak results with only a few dozen invites per friend. Trust the model
  only if `evaluate` beats the baseline on your data.
- It predicts replies to invites. It does not infer mood, loyalty, relationships
  or life events, and it knows nothing about exams, travel or illness.
- Tell friends what you log, show it to them if they ask, and delete it if they
  change their mind. Don't log messages, location or social media activity.
