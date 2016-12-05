系统设计本身不是一蹴而就的，需要在设计与开发之间不断的调整变更和演进。所以代码就避免不了要变动，而Jhipster框架中，基础的变更都可以由Jhipster-uml这个工具去，它非常棒，很快捷方便的能修改基础结构，如domain、service、resource、angular-page、angular-service、angular-controller、backend testcase、front-end testcase，一应俱全。真的能节省很多开发时间。

唯一的问题是，Jhipster-generate生成的代码并不就是我们期望的目标代码，我们总是避免不了要扩展另外的功能，另外的页面等等。前期没有想到这一点，很多东西都是在生成代码基础上直接扩展的。于是在后面调整设计的时候，需要很频繁的去一个文件一个文件合并，这很不好。
所以这里要想个办法解决掉这个问题。

以下是我在开发过程中的一个实践，基本满足了我扩展部分与JHipster原生部分完美支撑的要求，他们互不影响。

> 服务后端扩展得频繁的有Resource、Repository。对于Resource，使用新类ExtResource来持有扩展的API。而Repository尽量少改，现在没有什么好办法既符合Jhipster生成结果，又满足扩展需求的。
> 前端扩展得比较多，domain.service、domain-list-page、domain.state、domain-detail-page、domain-dialog-page都有。这块初步想法是有新的扩展，另用一个目录ext来包含。

|                 | Jhipster Generate  | Custom Coding                    | Note                                                                                                                                                                                      |
|-----------------|--------------------|----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Back-end target | Resource           | ResourceExt                      | Jhipster Generate生成的Resource需要扩展时，写到新类ResourceExt中，ResourceExt与Resource提供同样的API接口地址                                                                              |
|                 | Repository         | RepositoryExt extends Repository | Jhipster Generate生成的Repository需要扩展时，写到新类RepositoryExt中，RepositoryExt继承Repository                                                                                         |
| angular-js      | state.js           | state.ext.js                     | 扩展的路由代码写到state.ext.js中，ext实现增强、丰富state原有的内容                                                                                                                        |
|                 | service.js         | service.ext.js                   | 扩展的服务代码写到service.ext.js中，ext丰富原有的service服务                                                                                                                              |
|                 | controller.js      | controller.ext.js                | 扩展的控制器代码写到controller.ext.js中，controller.ext.js可以选择对原有controller的完全替代或仅作为补充                                                                                  |
| ui              | delete.dialog.html | delete.dialog.ext.html           | 删除提示窗口页面。 这块很少改动，需要改的时候，新创建一个文件。修改路由使请求路由到新页面即可                                                                                             |
|                 | detail.html        | detail.ext.html                  | 实体详情展示页面。 一般需要改动字典和实体显示，用名称替换掉原有的id。前期可以尽量不改这个。后期整体设计稳定了，再来统一改掉这块。实在要改的话，也可以参考删除提示窗口页面的修改方式修改。 |
|                 | dialog.html        | dialog.ext.html                  | 新增实体页面。 同上。                                                                                                                                                                     |
|                 | list.html          | list.ext.html                    | 实体列表页面。 同上。                                                                                                                                                                     |
| common          | /entities/domain   | /ext/domain                      | 在前端代码目录中，将生成的代码目录与扩展目录分开存放。                                                                                                                                    |