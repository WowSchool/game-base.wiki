# GameBase

`所有游戏需要挂在到根节点上的组件`



## Properties

- `Collision System`: 开启碰撞检测
- `Debug Collision`: 开启调试碰撞检测

## Methods

### addPrefabToScene (dir, name = dir, compName = name):Promise
动态实例化预置并添加到当前场景

----

### instantiatePrefab (dir, name = dir):Promise
实例化预置，并在Promise中返回对应节点，但不添加到场景汇总

----

### saveAudio (audioName:String, audioUrl:String, comp:Component|cc.Node = this):void
- `audioName`: 音频名字，无扩展名
- `audioUrl`: 远程音频URL
- `node`: 要绑定的节点，默认是Main.js组件

类似PropList，将音频绑定到组件属性上，属性名前缀是`audio`

----

### playAudio(audioName, node):AudioId
播放音频

Example:
```js
  // congrat.mp3通过PropList组件绑定到Main.js上 并在Main.js实例上创建了 this.audioCongrat属性（是audio的url）
  // 你可以通过 cc.audioEngine.play(this.audioCongrat)来播放这个音频
  // 也可以通过下面函数来播放。
  // 通常我们需要从某个字符串构造要播放的音频名字：cc.audioEngine.play(this['audio' + name[0].toUpperCase() + name.substr(1));
  // playAudio封装了这个代码，你可以简单地: this.playAudio(name);
  this.playAudio('congrat');
```
----

### playAudioPromise(audioName, node):Promise
播放音频

Example:
```js
// node如果为空，则会在Main.js实例上查找对应音频url。如果不为空，则需要通过PropList在对应节点绑定audio（注意，在非Canvas节点绑定audio需要节点名称以$结尾)
this.playAudioPromise(name, this.node$).then(() => {
  console.log(`${name}播放完毕!`);
});
```
----

### runActionPromise(node, ...actions):Promise
执行action并返回Promise

Example:
```js
this.runActionPromise(this.player, cc.moveTo(1, 100, 100)).then(() => {
  // console.log('player moved to (100,100)');
});
```
----

### runActionPromiseWithArg(node, args, ...actions):Promise
执行action并返回Promise

Example:
```js
cc.Class({
  doSomeAction () {
    const args = this.calculateArgs();
    return this.runActionPromiseWithArg(this.player, args, cc.rotateBy(1,90), cc.moveTo(1,100,100));
  },
  onSomeEvent () {
    this.doSomeAction().then(args => {
      consol.log(args);
    });
  }
})
```
----

### setResourceHost (host):void
设置游戏CDN路径，比如 `https://files.lingobus.com/common/games`,注意，结尾没有'/'。
这个属性一般不需要在代码中调用。在`Canvas`节点上填写即可：
![image](/uploads/025a123aa455679f5f3e7d76d03e7c3c/image.png)

----

### setDirectory (dir:String):GameBase
设置游戏CDN目录

----

### urlOf (filename:String):String

- `filename`: 文件名

返回 resource host，directory，filename拼接而的的url

----

### loadConfig (filename:String = 'config.json'):Promise
加载游戏配置

当加载成功后会出发`config-loaded`事件。可以通过`cc.game.once('config-loaded',...)`注册事件处理函数

----

### loadImage (filename:String, asSpriteFrame:Boolean = true):Promise
- `filename`: 包含后缀的文件名（不是url）
- `asSpriteFrame`: 加载一张图片,如果`asSpriteFraem`为真，则会将Texture保存在一个SpriteFrame里并返回这个SpriteFrame

----

### loadImages (filenames: Array<String>, asSpriteFraem:Boolean = true):Promise
- `filenames`:包含后缀的文件名数组（不是url)

----

### loadAudio (filename:String): Promise

- `filename`: 包含后缀的文件名（不是url）

----

### loadAudios (filenames: Array<String>):Promise
- `filenames`:包含后缀的文件名数组（不是url)


# 示例代码

## 从CDN加载游戏配置并初始化资源

```js
// Main.js

cc.Class({
  onLoad () {
    //...
  },
  start() {
    this.setDirectory('shoot-fruits').loadConfig().then(config => {
      // see http://files.lingobus.com/common/tmp/shoot-fruits/config.json
      const pngs = config.items.map(it => [this.urlOf(it + '.png')]);

      // 下载图片并添加到对应节点上
      this.loadImages(pngs).then( frames => {
        this.target$.fruit.forEach((f,i) => {
          const frame = f.getComponent(cc.Sprite).spriteFrame = frames[i];
          frame.name = config.items[i];
        });
        // 初始化游戏
        this.init();
      });

      // 下载音频
      const mp3s = config.items.map(it => [this.urlOf(it + '.mp3')]);
      this.loadAudios(mp3s).then(audios => {
        // 将音频对应url保存到 this.target$节点上，之后可以通过this.playAudio(name, this.target$)来播放
        audios.map((url, i) => this.saveAudio(config.items[i], url, this.target$));
      })
    });
  }
  }
})

```

## 动态实例化预置并添加到当前场景

```js
this.addPrefabToScene('prefab-finish-dialog', 'FinishDialog').then(dialog => {
  //将节点保存在属性中
  this.finishDialog = dialog

  //初始化事件处理函数
  dialog.onButtonClicked = e => {
    if (e.target.name === 'button1') {
      //返回课程
    } else {
      this.shuffleTails();
      this.randomAnimals();
      this.showNextAnimal();
      // 关闭对话框
      dialog.hide();
    }
  };
}).catch(console.error);
```