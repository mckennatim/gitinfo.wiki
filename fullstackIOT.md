<[home](home)
# the IOT fullstack

Is comprised of
- ESP C++ code on devices (e:/fs/iot3)
- MQTT broker (nginx node)
- Express server (nginx node)
- MYSQL database
- MongoDB database (for broker and auth)
- Authentication Shared by all iot apps and regular apps
- FrontEnd Apps (react)
 
## incremental improvement 1/23

[ESP](https://github.com/mckennatim/iot3/blob/main/my/description.md) (e:/fs/iot3) for better recovery from loss of wifi and to drop back to default code when not connected 

[FrontEnd](https://github.com/mckennatim/v18/blob/main/iot/README.md) (/home/tim/www/react/v18/iot) replacing of navigo and redux with context and history for a more responsive/multipane setup. No longer using the mqtt-hooks in the npm repo.

`Authentication Signin` - Either figure out a way to use a hooks2/iot/signin from /v18/iot and similar in production, OR add signin within every app.

## ### steps to begin a project

1. select a device id that hasn't been used
1. create a project name and a `fs/iot3/my/conf` directory named <DEVID><APPID> with the typical 4 files CONFIG.cpp, CONFIG.h <DEVID><APPID>.json and .md files
1. 

- for each device assign and name your inputs 





