# Api接口介绍
与Hook工具通讯接口，主要针对一些主要操作，比如说像某一个用户发送数据，同意好友申请，同意加群申请等等这类主动操作

# 通讯介绍
易语言需要监听端口，而且外网可以直接访问到这个端口
发送数据方式为json字符串(中文不可以转unicode)
<< >> 这2个符号是必须要的，用作转义截取JSON数据的

# 获取列表（群、好友、公众号）
    <<{
        "function":"getFriendList", 
        "time":"1511772271", # 服务器时间戳
        "sign":"" # 必要参数 md5(auth_key . time)
    }>>


# 获取群成员列表
    <<{
        "function":"getMembers", 
        "group_wxid":"", # 群id
        "time":"1511772271", # 服务器时间戳
        "sign":"" # 必要参数 md5(auth_key . time)
    }>>


# 发送文字消息
    <<{
        "function":"sendMsg", #发送消息
        "wxid":"5305302988@chatroom",# 群为群id，用户为用户id
        "type":"1", # 1文字 2图片 3文件 4名片 5链接
        "msg":"这是一条文字消息", # 消息内容
        "time":"1511772271", # 服务器时间戳
        "sign":"" # 必要参数 md5(auth_key . time)
    }>>

# 发送图片消息
    <<{
        "function":"sendMsg", #发送消息
        "wxid":"5305302988@chatroom",# 群为群id，用户为用户id
        "type":"2", # 1文字 2图片 3文件 4名片 5链接
        "imgName":"test.jpg", # 图片名称，用户保存到本地，如重复会优先读取本地文件
        "imgUrl":"http://opb1hhqzs.bkt.clouddn.com/201711271610372297", # 图片链接
        "time":"1511772271", # 服务器时间戳
        "sign":"" # 必要参数 md5(auth_key . time)
    }>>


# 发送文件消息
    <<{
        "function":"sendMsg", #发送消息
        "wxid":"5305302988@chatroom",# 群为群id，用户为用户id
        "type":"3", # 1文字 2图片 3文件 4名片 5链接
        "fileName":"test.jpg", # 文件名称
        "fileUrl":"http://opb1hhqzs.bkt.clouddn.com/201711271610372297", # 文件下载地址
        "time":"1511772271", # 服务器时间戳
        "sign":"" # 必要参数 md5(auth_key . time)
    }>>

# 发送名片消息
    <<{
        "function":"sendMsg", #发送消息
        "wxid":"5305302988@chatroom",# 群为群id，用户为用户id
        "type":"4", # 1文字 2图片 3文件 4名片 5链接
        "data":{
            "wxid":"",# 分享微信ID
            "nickname":""# 分享名片昵称(可自定义)
        }
        "time":"1511772271", # 服务器时间戳
        "sign":"" # 必要参数 md5(auth_key . time)
    }>>

# 发送链接消息
    <<{
        "function":"sendMsg", #发送消息
        "wxid":"5305302988@chatroom",# 群为群id，用户为用户id
        "type":"5", # 1文字 2图片 3文件 4名片 5链接
        "data":{
            "title":"",# 链接标题
            "content":""# 描述信息
            "url":"", # 链接
            "img":"" #图片地址
        }
        "time":"1511772271", # 服务器时间戳
        "sign":"" # 必要参数 md5(auth_key . time)
    }>>
    
    
# 发送群@消息（只能发文字）
    <<{
        "function":"sendMsgAtUser", #发送@消息
        "group_wxid":"5305302988@chatroom",
        "at_wxid":"", # @用户的微信ID
        "msg":"@你 测试信息",# @某某人这个是需要要的，后面拼装消息信息就可以了
        "time":"1511772271", # 服务器时间戳
        "sign":"" # 必要参数 md5(auth_key . time)
    }>>
    
    
# 同意好友申请
    <<{
        "function":"acceptFriend", 
        "v1":"",# 好友申请事件的参数v1开头的
        "v2":"", # 好友申请事件的参数v2开头的
        "time":"1511772271", # 服务器时间戳
        "sign":"" # 必要参数 md5(auth_key . time)
    }>>
        

# 添加好友
    <<{
        "function":"addFriend", 
        "wxid":"",# 添加人的wxid
        "desc":"", # 申请备注信息
        "time":"1511772271", # 服务器时间戳
        "sign":"" # 必要参数 md5(auth_key . time)
    }>>
    
# 删除好友
    <<{
        "function":"deleteFriend", 
        "wxid":"",# 需要删除的好友wxid
        "time":"1511772271", # 服务器时间戳
        "sign":"" # 必要参数 md5(auth_key . time)
    }>>
    



# 群-发送群邀请
    <<{
        "function":"roomAddUser", #邀请用户加入群聊
        "group_wxid":"5305302988@chatroom",
        "wxid":"", # 被邀请人微信ID
        "invite_type":"1",# 0直接邀请，1发送链接用户点击进入
        "time":"1511772271", # 服务器时间戳
        "sign":"" # 必要参数 md5(auth_key . time)
    }>>

# 群-踢出群聊
    <<{
        "function":"roomKickUser",
        "group_wxid":"5305302988@chatroom",
        "wxid":"", # 踢出成员wxid
        "time":"1511772271", # 服务器时间戳
        "sign":"" # 必要参数 md5(auth_key . time)
    }>>



# 群-设置群名称
    <<{
        "function":"roomSetName",
        "group_wxid":"5305302988@chatroom",
        "name":"", # 群名称
        "time":"1511772271", # 服务器时间戳
        "sign":"" # 必要参数 md5(auth_key . time)
    }>>

# 群-设置群公告
    <<{
        "function":"roomSetAnnouncement",
        "group_wxid":"5305302988@chatroom",
        "msg":"", # 消息
        "time":"1511772271", # 服务器时间戳
        "sign":"" # 必要参数 md5(auth_key . time)
    }>>

# 群-退出群聊
    <<{
        "function":"roomExit",
        "group_wxid":"5305302988@chatroom",
        "time":"1511772271", # 服务器时间戳
        "sign":"" # 必要参数 md5(auth_key . time)
    }>>

# 群-创建群聊
    <<{
        "function":"roomCreate",
        "wxidArr":[
            "",#好友wxid
        ],
        "room":{
            "name":"",# 群聊名称
            "msg":"",# 创建成功后会自动发送@所有人的欢迎语
        }
        "time":"1511772271", # 服务器时间戳
        "sign":"" # 必要参数 md5(auth_key . time)
    }>>

