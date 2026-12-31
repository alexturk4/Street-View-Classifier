# Street-View-Classifier
Using Google StreetView API, this uses deep learning to predict where an image from a random spot in a city was taken

This project is modeled after playing the game GeoGuessr, in which the player is
shown a Google StreetView image from a random spot in the world and their objective
is to guess where they are

It works by first downloading an updated list of the largest cities within the 
US, and then will query the Google Maps StreetView API to download images from 
random spots in the largest n cities. Using a pretrained deep learning image classification model, it learns what relevant features distinguish the cities.
 
After being shown an image of a random spot in a city it tries to classify from which city the photo was taken

## Google Maps API key

Enable the Street View Static API in a Google Cloud project with billing enabled.
Create an API key restricted to that API and, where practical, restrict it to the
IP addresses from which the notebook will run. Set `GOOGLE_MAPS_API_KEY` in the
environment before starting Jupyter:

```bash
read -rs -p "Google Maps API key: " GOOGLE_MAPS_API_KEY
echo
export GOOGLE_MAPS_API_KEY
```

In Google Colab, add the key to Secrets as `GOOGLE_MAPS_API_KEY`, enable notebook
access, and run this cell before the API configuration cell:

```python
import os
from google.colab import userdata

os.environ["GOOGLE_MAPS_API_KEY"] = userdata.get("GOOGLE_MAPS_API_KEY")
```

Do not paste keys into notebook cells or commit them. API request URLs contain
the key, so avoid sharing notebook outputs or error traces that include URLs.
