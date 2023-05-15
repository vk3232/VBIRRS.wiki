
# Vision Based Intelligent Recipe recommendation System 

Web based recipe recommendation system to provide food recipes by taking image of vegetables. The deep learning model trained in order to detect the vegetable's present in image.  


## Web Development
The web section consists of various dynamic pages. the Django based backend and simple front end with HTML, CSS, JS.

following are list the web sections:
- Signup
- Login
- Home 
- Index
- Contact
- About

### Previews
[[imgs/preview/home.png]]
[[imgs/preview/Signup.png]]
[[imgs/preview/get_v.png]]
[[imgs/preview/got.png]]


## Deep Learning 

Deep Learning Algorithm Yolov7 is Trained and Tested on custom vegetable dataset. the performance is evaluated by confusion matrix.
[[imgs/detected/mat.png]]

### Results

| [[imgs/detected/1.jpg]] | [[imgs/detected/2.jpg]] | 
| :-------- | :------- | 
| [[imgs/detected/3.jpg]] | [[imgs/detected/5.jpg]] | 

## Optimizations

The re-writing of Achor box on image is remove to achieve faster response time and reduce unnecessary computing. 


## Tech Stack

**Client:** HTML, CSS, JS, Ajax

**Server:** Django, PyTorch, Tensorflow



## Run Locally

Clone the project

```bash
  git clone https://github.com/kunalavghade/VBIRRS
```

Go to the project directory

```bash
  cd VBIRRS
```


Start the server

```bash
  python manage.py runserver
```

