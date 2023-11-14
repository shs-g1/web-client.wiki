# 에러 로그
Error: error:0308010C:digital envelope routines::unsupported
    at new Hash (node:internal/crypto/hash:68:19)
    at Object.createHash (node:crypto:138:10)
    at module.exports (C:\Users\User\Desktop\project\web-client\node_modules\webpack\lib\util\createHash.js:90:53)   
    at NormalModule._initBuildHash (C:\Users\User\Desktop\project\web-client\node_modules\webpack\lib\NormalModule.js:401:16)
    at handleParseError (C:\Users\User\Desktop\project\web-client\node_modules\webpack\lib\NormalModule.js:449:10)   
    at C:\Users\User\Desktop\project\web-client\node_modules\webpack\lib\NormalModule.js:481:5
    at C:\Users\User\Desktop\project\web-client\node_modules\webpack\lib\NormalModule.js:342:12
    at C:\Users\User\Desktop\project\web-client\node_modules\loader-runner\lib\LoaderRunner.js:373:3
    at iterateNormalLoaders (C:\Users\User\Desktop\project\web-client\node_modules\loader-runner\lib\LoaderRunner.js:214:10)
    at iterateNormalLoaders (C:\Users\User\Desktop\project\web-client\node_modules\loader-runner\lib\LoaderRunner.js:221:10)
    at C:\Users\User\Desktop\project\web-client\node_modules\loader-runner\lib\LoaderRunner.js:236:3
    at runSyncOrAsync (C:\Users\User\Desktop\project\web-client\node_modules\loader-runner\lib\LoaderRunner.js:130:11)
    at iterateNormalLoaders (C:\Users\User\Desktop\project\web-client\node_modules\loader-runner\lib\LoaderRunner.js:232:2)
    at Array.<anonymous> (C:\Users\User\Desktop\project\web-client\node_modules\loader-runner\lib\LoaderRunner.js:205:4)
    at Storage.finished (C:\Users\User\Desktop\project\web-client\node_modules\enhanced-resolve\lib\CachedInputFileSystem.js:55:16)
    at C:\Users\User\Desktop\project\web-client\node_modules\enhanced-resolve\lib\CachedInputFileSystem.js:91:9      
C:\Users\User\Desktop\project\web-client\node_modules\react-scripts\scripts\start.js:19
  throw err;
  ^

Error: error:0308010C:digital envelope routines::unsupported
    at new Hash (node:internal/crypto/hash:68:19)
    at Object.createHash (node:crypto:138:10)
    at module.exports (C:\Users\User\Desktop\project\web-client\node_modules\webpack\lib\util\createHash.js:90:53)   
    at NormalModule._initBuildHash (C:\Users\User\Desktop\project\web-client\node_modules\webpack\lib\NormalModule.js:401:16)
    at C:\Users\User\Desktop\project\web-client\node_modules\webpack\lib\NormalModule.js:433:10
    at C:\Users\User\Desktop\project\web-client\node_modules\webpack\lib\NormalModule.js:308:13
    at C:\Users\User\Desktop\project\web-client\node_modules\loader-runner\lib\LoaderRunner.js:367:11
    at C:\Users\User\Desktop\project\web-client\node_modules\loader-runner\lib\LoaderRunner.js:233:18
    at context.callback (C:\Users\User\Desktop\project\web-client\node_modules\loader-runner\lib\LoaderRunner.js:111:13)
    at C:\Users\User\Desktop\project\web-client\node_modules\babel-loader\lib\index.js:51:103 {
  opensslErrorStack: [ 'error:03000086:digital envelope routines::initialization error' ],
  library: 'digital envelope routines',
  reason: 'unsupported',
  code: 'ERR_OSSL_EVP_UNSUPPORTED'
}

Node.js v20.9.0

***

# 해결책

터미널에 아래와 같이 입력\
`
$ npm install react-scripts@latest
`

react-script 버전 문제로 확인됨

### 참고
https://github.com/matiasdelellis/facerecognition/issues/613

