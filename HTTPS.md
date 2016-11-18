http://gaobusi.iteye.com/blog/1489844
ios项目绕过证书访问https程序
- (BOOL)connection:(NSURLConnection *)connection canAuthenticateAgainstProtectionSpace:(NSURLProtectionSpace *)protectionSpace {  
    return [protectionSpace.authenticationMethod isEqualToString:NSURLAuthenticationMethodServerTrust];  
}  
  
- (void)connection:(NSURLConnection *)connection didReceiveAuthenticationChallenge:(NSURLAuthenticationChallenge *)challenge {  
    if ([challenge.protectionSpace.authenticationMethod isEqualToString:NSURLAuthenticationMethodServerTrust])  
        //if ([trustedHosts containsObject:challenge.protectionSpace.host])  
            [challenge.sender useCredential:[NSURLCredential credentialForTrust:challenge.protectionSpace.serverTrust]   
                 forAuthenticationChallenge:challenge];    
    [challenge.sender continueWithoutCredentialForAuthenticationChallenge:challenge];  
}  

///////////////////////////////////////////////////////////////////////////////////////////////////  
- (void)connection:(NSURLConnection *)connection  
didReceiveAuthenticationChallenge:(NSURLAuthenticationChallenge *)challenge{  
    //修改  
    if ([challenge.protectionSpace.authenticationMethod isEqualToString:NSURLAuthenticationMethodServerTrust])  
        [challenge.sender useCredential:[NSURLCredential credentialForTrust:challenge.protectionSpace.serverTrust] forAuthenticationChallenge:challenge];  
    [challenge.sender continueWithoutCredentialForAuthenticationChallenge:challenge];  
      
    TTDCONDITIONLOG(TTDFLAG_URLREQUEST, @"  RECEIVED AUTH CHALLENGE LOADING %@ ", _urlPath);  
    [_queue loader:self didReceiveAuthenticationChallenge:challenge];  
}  
  
//添加  
- (BOOL)connection:(NSURLConnection *)connection canAuthenticateAgainstProtectionSpace:(NSURLProtectionSpace *)protectionSpace {  
    return [protectionSpace.authenticationMethod isEqualToString:NSURLAuthenticationMethodServerTrust];  
}


============================================================================
http://blog.csdn.net/mamong/article/details/24472851
IOS HTTPS证书问题
- (BOOL)connection:(NSURLConnection *)connection canAuthenticateAgainstProtectionSpace:(NSURLProtectionSpace *)protectionSpace  
{  
    NSLog(@"处理证书");  
    return [protectionSpace.authenticationMethod isEqualToString:NSURLAuthenticationMethodServerTrust];  
} 
- (void)connection:(NSURLConnection *)connection didReceiveAuthenticationChallenge:(NSURLAuthenticationChallenge *)challenge  
{  
    if (trusted) {  
        [challenge.sender useCredential:[NSURLCredential credentialForTrust:challenge.protectionSpace.serverTrust] forAuthenticationChallenge:challenge];  
    } else {  
        [challenge.sender cancelAuthenticationChallenge:challenge];  
    }  
} 
// 获取der格式CA证书路径  
NSString *certPath = [[NSBundle mainBundle] pathForResource:@"ca" ofType:@"der"];  
// 提取二进制内容  
NSData *derCA = [NSData dataWithContentsOfFile:certPath];  
  
// 根据二进制内容提取证书信息  
SecCertificateRef caRef = SecCertificateCreateWithData(NULL, (__bridge CFDataRef)derCA);  
// 形成钥匙链  
NSArray * chain = [NSArray arrayWithObject:(__bridge id)(caRef)];  
  
caChainArrayRef = CFBridgingRetain(chain);  
  
// 取出服务器证书  
SecTrustRef trust = [[challenge protectionSpace] serverTrust];  
  
SecTrustResultType trustResult = 0;  
// 设置为我们自有的CA证书钥匙连  
int err = SecTrustSetAnchorCertificates(trust, caChainArrayRef);  
if (err == noErr) {  
    // 用CA证书验证服务器证书  
    err = SecTrustEvaluate(trust, &trustResult);  
}  
CFRelease(trust);  
// 检查结果  
BOOL trusted = (err == noErr) && ((trustResult == kSecTrustResultProceed)||(trustResult == kSecTrustResultConfirm) || (trustResult == kSecTrustResultUnspecified));


iOS 9之适配ATS
使用nscurl对服务器进行检测:
:nscurl --ats-diagnostics --verbose https://google.com
============================================================================
============================================================================
============================================================================
============================================================================
============================================================================
http://www.jianshu.com/p/5969bbb4af9f 别说你会AFNetworking3.0/NSURLSession
http://www.jianshu.com/p/6b9c8bd5005a iOS开发HTTPS实现之信任SSL证书和自签名证书
https://github.com/cos6meteors/YMHttpsTest iOS开发信任SSL证书和自签名证书实现HTTPS
http://www.jianshu.com/p/4b5d2d47833d iOS - HTTPS
http://www.cocoachina.com/ios/20150811/12947.html 打造安全的App！iOS安全系列之 HTTPS
http://www.cnblogs.com/jys509/p/5001566.html AFNetWorking https SSL认证
http://www.jianshu.com/p/20d5fb4cd76d/comments/4155666 iOS中AFNetworking HTTPS的使用