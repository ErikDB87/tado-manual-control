# tado-manual-control
Using tado's API to easily make heating schedules, to set TVR's to `MANUAL` or to set them back to `SCHEDULE`

## Goal
It annoyed me that the only way to change tado schedules, is to add/edit every block manually in the mobile or web app. I wanted something more manageable.

I finally went with an approach that creates an `ods` file per zone, and in that zone, a sheet per day within the schedule type (so `0_MONDAY_TO_SUNDAY`, `1_MONDAY_TO_FRIDAY`, `1_SATURDAY`, `1_SUNDAY`, `2_MONDAY`, `2_TUESDAY` etc.).

Within each sheet the setup is very basic: in column A is the begin hour of the schedule block, in column B the end hour, and in column C the temperature. The first begin hour and the last end hour must always be `00:00`.

While I was working on this script, tado announced it would limit API calls to 100 per day. Out of necessity, I decided to add limited TVR control.

## Parameters
(For now, this README lacks information about required parameters. Use `--help` to figure them out.)

## Features
### Download schedules
The script can download all schedules to above mentioned `ods` files.

### Upload schedules
It can also upload from these files (after you've made manual changes).

### Check schedule type
There's also the possibility to check whether schedule type all zones are in (`ONE_DAY`, `THREE_DAY` or `SEVEN_DAY`).

### Set schedule type
You can also set all zones to the same schedule type. I didn't provide a per-zone solution, but it's easy to implement it yourself, of course.

### Set the temperature for a specific zone
Because the openHAB tado binding became unusable due to tado's API call limit, I added the function to set the temperature for a specific zone.

### Reactivate schedule mode for a specific zone
Logically, I also added a way to reactivate the schedule for a specific zone.

### Get rate limit info
Every command ends by showing the rate limit info. `get_rate_limit_info` shows only that.

### Get `home_state`
You can check whether your tado system thinks you're home or not.

### Set `home_state`
You can set whether you're home or not.

### Remove `home_state`
You can remove a manually set home state.

## Requirements
Obviously, the file `requirements.txt` contains requirements.

The script works with the official `libtado` release. To use a workaround for tado's API limit (https://github.com/s1adem4n/tado-api-proxy), add this line to the script, above `t = Tado(...)`, with your proxy's address:
```
Tado.api = 'http://192.168.1.10:52069/api/v2'
```
Be careful, though: https://github.com/s1adem4n/tado-api-proxy/issues/11

## Settings
The script doesn't require much personalization, except for three variables (which are already set to a default):
```
* temperature_unit_choice = 0              # Set to 0 or 1. (0 = Celsius, 1 = Fahrenheit)
* token_file_path = ...                    # The path of the json file where the Tado refresh token is stored.
* sheets_dir = ...                         # The directory in which you want to store the sheets.
```

By default, the token file and the sheets are stored in the same folder as the script, so this also works when you use the script in openHAB (https://community.openhab.org/t/very-partial-tado-binding-alternative/166355).

## API calls
I started working on this before tado came up with its idiotic idea to limit API calls to 100 per day. But I was almost done, so I finished it anyway. Every command makes 1 call to log in. On top of that:
* `download_schedules`: 1 call to get all your zones, then 3 calls per zone
* `upload_schedules`: 3 calls per zone
* `check_schedule_types`: 1 call to get all your zones, then 1 call per zone
* `set_schedule_type`: 1 call to get all your zones, then 1 call per zone
* `manualtemp`: 1 call
* `back_to_schedule`: 1 call
* `get_rate_limit_info`: no extra calls
* `remove_home_state`: 1 call
* `get_home_state`: 1 call
* `set_home_state`: 1 call

## Acknowledgements
Guided by an article I found online (https://samharrison.science/posts/tado-heating-python-api/), I found two python libraries which used the unofficial tado API (https://kritsel.github.io/tado-openapispec-v2/swagger):
* python-tado (https://pypi.org/project/python-tado/) - I ran into an issue, which I couldn't resolve quickly. The problem was probably on my end, but I moved on...
* libtado (https://libtado.readthedocs.io/en/latest/) - This is the library I ended up using. The script is written for version `4.3.1`.

I'm sure both libraries have value, and both deserve being honored.

Also s1adem4n deserves credit for his workaround around tado's API limit: https://github.com/s1adem4n/tado-api-proxy.

## Possible enhancements
I haven't done a lot of alpha testing, so any suggestions are welcome!
