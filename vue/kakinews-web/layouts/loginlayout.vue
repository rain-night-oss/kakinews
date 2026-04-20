<template>
  <div>
   <!--头部导航--> 
  <header class="head-login"> 
   <div class="wrapper"> 
    <div class="sui-navbar"> 
     <div class="navbar-inner"> 
      <a href="/" class="sui-brand"> <img src="~assets/img/asset-logo-black.png" alt="社交" /> </a> 
      <span class="login-text">| 登录注册</span> 
     </div> 
    </div> 
   </div>
  </header> 
 

   
    <nuxt/>

    <!-- 脚部-->
     <div class="footer"> 
      <div class="wrapper"> 
        <div class="footer-bottom"> 
        <div class="link"> 
          <dl> 
          <dt>
            网站相关
          </dt> 
          <dd>
            关于我们
          </dd> 
          <dd>
            服务条款
          </dd> 
          <dd>
            帮助中心
          </dd> 
          <dd>
            编辑器语法
          </dd> 
          </dl> 
          <dl> 
          <dt>
            常用链接
          </dt> 
          <dd>
            <a href="gitee.com">码云</a>
          </dd> 
          </dl> 
          <dl> 
          <dt>
            联系我们
          </dt> 
          <dd>
            联系我们
          </dd> 
          <dd>
            加入我们
          </dd> 
          <dd>
            建议反馈
          </dd> 
          </dl> 
          <dl> 
          <dt>
            关注我们
          </dt> 
          <dd>
            微博
          </dd> 
          <dd>
            twitter
          </dd> 
          </dl> 
          <div class="xuke"> 
          <h3>内容许可</h3> 
          <p>除特别说明外，用户内容均采用知识共享署名-非商业性使用-禁止演绎4.0 国际许可协议 (CC BY-NC-ND 4.0) 进行许可</p> 
          <p>本站由 码云用户KakiNaKajima 提供更新服务</p> 
          </div> 
        </div> 
        <p class="Copyright">Copyright &copy; 20200329 Kaki博客 Kaki新闻 参天大树考试系统 当前版本 v2.0.1</p> 
        </div> 
      </div> 
  </div> 
 
  </div>
</template>

<script>
import '@/assets/plugins/normalize-css/normalize.css'
import '@/assets/plugins/yui/cssgrids-min.css'
import '@/assets/plugins/sui/sui.min.css'
import '@/assets/plugins/sui/sui-append.min.css'
import '@/assets/plugins/font-awesome/css/font-awesome.min.css'
import '@/assets/css/widget-base.css'
import '@/assets/css/widget-head-foot.css'

export default {
  
}
</script>

