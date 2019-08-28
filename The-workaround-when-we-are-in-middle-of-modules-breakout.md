the exist installation document [hygieia getting started](http://hygieia.github.io/Hygieia/getting_started.html) is broken when we are in middle of [modules breadkout](https://github.com/Hygieia/Hygieia/wiki/Hygieia-2019-Roadmap-(draft,-work-in-progress)) 


I spend 3 days to fingure it out. The simplest solution is, 

Clone the repo api directly under Hygieia repo. 

```
# Make sure [your java version is 8](https://github.com/Hygieia/Hygieia/issues/2829#issuecomment-494598110)
git clone https://github.com/Hygieia/Hygieia.git
cd Hygieia
git clone https://github.com/Hygieia/api.git
# run the build commands
# `mvn clean install package` in seperate repo `hygieia-core`, folder `api` and repo `hygieia`
# set up properties files
docker-compose up -d 
```

You do need update `docker-compose.yml`, because the part of `api` has been moved out in latest commit, because of modules breakout. 

```
  api:
    build: api
    image: hygieia-api
    depends_on:
      - db-setup
    ports:
      - "8080:8080"
```

You can reference it from this commit: 

https://github.com/Hygieia/Hygieia/blob/924bf1e4a4b5aed15152694a30038701ba4053ba/docker-compose.yml#L18-L23