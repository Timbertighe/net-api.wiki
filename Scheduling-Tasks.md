# Task Scheduling
    There is occasionally a need to schedule tasks.
    For example, to clear out temporary URLs that display status updates, after they have not been needed for some time.

## Methods
    There are two ways to schedule tasks:
    * At a particular date/time, running only once
    * After x number of minutes, repeating every x minutes

## AP Scheduler
    The main app.py file creates an APScheduler object, initialises with the Flask app, and saves its location in a config dictionary for use later by other modules.

```python
from flask_apscheduler import APScheduler

sched_obj = APScheduler()
sched_obj.init_app(app)
config.API['scheduler'] = sched_obj
```

## Class Instantiation
    The Schedule class is instantiated, to represent the scheduled task. The class is passed the function to be scheduled during instantiation, as well as a scheduler object.
    The schedule_at() method schedules a task to be run at a specific time, and only once.
    The schedule_every() method schedules a task to be run every x minutes, repeatedly.
    The start() method starts the job

## Example
    This is a simple example that creates a function called 'test', which prints to the terminal.
    This function is schedule to be run in one minutes time.

```python
# The Flask class is used to create the web server
# The APScheduler class is used to schedule tasks
# The scheduler object is stored in config, for access later
app = Flask(__name__)
sched_obj = APScheduler()
sched_obj.init_app(app)
config.API['scheduler'] = sched_obj


# Test scheduler function
def test():
    print("Test task")
    return


# Schedule the test task to run every 5 seconds
time = datetime.now() + timedelta(seconds=60)
test_sched = schedule.Schedule(test, config.API['scheduler'])
test_sched.schedule_at(time)
test_sched.start()

```









