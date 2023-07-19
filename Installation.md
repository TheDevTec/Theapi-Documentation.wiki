---

<p align="center">
  <img src="https://github.com/TheDevTec/Theapi-Documentation/assets/73041364/0cdad72f-8abd-430c-9e00-0a0d5e08fa38"></img>
</p>

---

<br/>

# Importing in basic Eclipse project
- Open "File" in left upper corner

<img width="500px" src="https://github.com/TheDevTec/Theapi-Documentation/assets/73041364/5072c659-7146-42f7-9b9f-066fbd74d4e8"></img>

- Click on Libraries

<img width="500px" src="https://github.com/TheDevTec/Theapi-Documentation/assets/73041364/f162064c-cfb7-4970-8a95-849de7cf71e5"></img>

- Add External JARs

<img width="500px" src="https://github.com/TheDevTec/Theapi-Documentation/assets/73041364/24c3dc4a-b640-48fd-955a-cfd875e45948"></img>

- Click "Apply" and enjoy TheAPI :)


# Importing in basic IntelliJ project
- Open "File" in left upper corner

<img width="500px" src="https://github.com/TheDevTec/Theapi-Documentation/assets/73041364/c8762259-713c-4bde-9f9f-468b71510449"></img>

- Select & Click "Project Structure"

<img width="500px" src="https://github.com/TheDevTec/Theapi-Documentation/assets/73041364/e857c8c7-bc03-4ef2-9356-cbd41c16a30e"></img>

- Go into "Libraries"

<img width="500px" src="https://github.com/TheDevTec/Theapi-Documentation/assets/73041364/8340d35b-d132-49b2-9a2c-123482e534b2"></img>


- Hit "+" at the top

<img width="500px" src="https://github.com/TheDevTec/Theapi-Documentation/assets/73041364/8071525e-828d-4d4a-afde-21e34af86215"></img>

- Select TheAPI.jar and click "OK"

- Go into "Modules" and set dependency as "Provided"

<img width="500px" src="https://github.com/TheDevTec/Theapi-Documentation/assets/73041364/6501351d-c7db-4a5d-936b-a3b5b01277e3"></img>

- Click Apply, and feel free to use TheAPI :)

# Importing in Maven project

## Option 1 (Using system dependency)
- Create folder "libs" in your project
- Then import from file
```html
<dependency>
    <groupId>me.devtec.theapi</groupId>
    <artifactId>TheAPI</artifactId>
    <version>1.0</version>
    <scope>system</scope>
    <systemPath>${project.basedir}/libs/TheAPI.jar</systemPath>
</dependency>
```
- Feel free to use TheAPI :)

## Option 2 (Adding TheAPI into your local-repo)
- Download TheAPI.jar
- Use this command in folder, where TheAPI currently is
```bash
mvn install:install-file \
   -Dfile=TheAPI.jar \
   -DgroupId=me.devtec.theapi \
   -DartifactId=TheAPI \
   -Dversion=1.0 \
   -Dpackaging=jar \
   -DgeneratePom=true
```
- And add into your project
```html
<dependency>
    <groupId>me.devtec.theapi</groupId>
    <artifactId>TheAPI</artifactId>
    <version>1.0</version>
    <scope>provided</scope>
</dependency>
```
- Feel free to use TheAPI :)

# Importing in Gradle project
- Create "libs" folder in your project
- Put here downloaded TheAPI.jar
- Add dependency and refer to file
```gradle
dependencies {
    compileOnly files('libs/TheAPI.jar')
}
```
- Feel free to use TheAPI :)