`<div id="modal-1000" class="modal fade modal-1000" role="dialog" aria-hidden="true">`
&nbsp;`<div class="modal-dialog">`
&nbsp;&nbsp;`<div class="modal-content"></div>`
&nbsp;`</div>`
`</div>`

`$(".js-modal-bar").on('loaded.bs.modal', function(){`
&nbsp;`$("#message").click(function(){`
&nbsp;&nbsp;`alert('message tip');`
&nbsp;`});`
`});`

事件类型	描述
show.bs.modal	show 方法调用之后立即触发该事件。如果是通过点击某个作为触发器的元素，则此元素可以通过事件的 relatedTarget 属性进行访问。
shown.bs.modal	此事件在模态框已经显示出来（并且同时在 CSS 过渡效果完成）之后被触发。如果是通过点击某个作为触发器的元素，则此元素可以通过事件的 relatedTarget 属性进行访问。
hide.bs.modal	hide 方法调用之后立即触发该事件。
hidden.bs.modal	此事件在模态框被隐藏（并且同时在 CSS 过渡效果完成）之后被触发。
loaded.bs.modal	从远端的数据源加载完数据之后触发该事件。
