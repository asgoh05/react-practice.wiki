npm -i gh-pages

package.json으로 가서 
root object 안에 추가:
```json
{ "homepage" : "https://[username].github.io/[repository-name]" }
```
package.json의 "script" object 안에 추가:
```json
{
   "script" : 
   {
      "deploy" : "gh-pages -d build",
      "predeploy" : "npm run build"
   }
}
```
업데이트되는데 시간이 조금 걸림(5분정도)

[출처]
https://nomadcoders.co/react-for-beginners/lectures/3293
