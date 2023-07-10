subscribers.js 的核心实现实际上主要是3个方法：emit()、on() 和 off()。

## emit() 方法

emit() 方法用于发布或者广播事件，包含特定的主题 topic 和需要传递给订阅者的数据。

```js
// 所有的订阅者信息
import _subscribers from './_subscribers'
import has from './has'
import _hasDirectSubscribersFor from './_hasDirectSubscribersFor'
import isTypedArray from './utils/isTypedArray'

/**
 * （异步）发布订阅主题信息
 * ========================================================================
 * 主题默认是异步发布的。确保在消费者处理主题时，主题的发起者不会被阻止。
 * ========================================================================
 * @method emit
 * @param {String} topic - （必须）主题名称
 * @param {Object} data - （必须）数据对象
 * @param {Boolean} async - (可选) 是否异步发布
 */
const emit = (topic, data, async = true) => {
  const execute = (topic) => {
    if (!_hasDirectSubscribersFor(topic)) {
      return false
    }

    _subscribers[topic].forEach((subscriber) => {
      // 针对 mqtt 消息服务返回的 Uint8Array 类似的 typed arrays 格式的数据
      // 采用 toString() 方法转化为普通（JSON）字符串
      const message = isTypedArray(data) ? data.toString() : data
      subscriber.callback(message)
    })
  }
  const deliver = () => {
    let subscriber = topic
    let position = topic.lastIndexOf('.')

    while (position !== -1) {
      subscriber = subscriber.substring(0, position)
      position = subscriber.lastIndexOf('.')

      execute(subscriber)
    }

    // 执行 topic 对应的处理器
    execute(topic)
    // 执行特殊 topic：'*'（监听全部消息的发布）
    execute('*')
  }

  if (!has(topic)) {
    return false
  }

  if (async) {
    setTimeout(deliver, 10)
  } else {
    deliver()
  }
}

export default emit

```

## on() 方法

on() 方法用于订阅事件特定的主题 topic 事件，并指定触发 topic 事件时回调函数处理器。

```js
import _subscribers from './_subscribers'
import isFunction from './utils/isFunction'
import guid from './utils/guid'

/**
 * 订阅主题，并给出处理器函数
 * ========================================================================
 * @method on
 * @param {String} topic - （必须）主题名称
 * @param {Function} handler - （必须）主题的处理器函数
 * @return {String|Boolean} - 唯一的 token 字符串，例如：'guid-1'。
 */
const on = (topic, handler) => {
  const token = guid()
  let subject = typeof topic === 'symbol' ? topic.toString() : topic

  if (!isFunction(handler)) {
    return false
  }

  /* istanbul ignore else */
  if (!_subscribers[subject]) {
    _subscribers[subject] = []
  }

  _subscribers[subject].push({
    topic: subject,
    callback: handler,
    token
  })

  return token
}

export default on

```

## off() 方法

off() 方法用于取消订阅主题 topic 事件。主题 topic 事件触发时，将不再执行任何业务逻辑。 

```js
import has from './has'
import _removeSubscriber from './_removeSubscriber'
import _removeSubscriberByToken from './_removeSubscriberByToken'

/**
 * 取消订阅主题
 * ========================================================================
 * @method off
 * @param {String} topic - （必须）订阅的主题
 * @param {Function|String} [token] - （可选）订阅主题的处理器函数或者唯一 Id 值
 */
const off = (topic, token) => {
  if (!has(topic)) {
    return false
  }

  if (token) {
    _removeSubscriberByToken(token)
  } else {
    _removeSubscriber(topic)
  }
}

export default off

```