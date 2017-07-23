You can set `heroku config:set GO_INSTALL_TOOLS_IN_IMAGE=true -a <app>` to install the go toolchain into the slug image so that it is available inside of a running dyno.

You can also set `heroku config:set GO_SETUP_GOPATH_IN_IMAGE=true -a <app>` to setup your code inside of a $GOPATH in the slug.

[According to this](https://github.com/heroku/heroku-buildpack-go/issues/169#issuecomment-273640745)

[Or this](https://devcenter.heroku.com/changelog-items/976)