## 一：pom需要引入的jar 包
``` java 
<!--jwt-->
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt</artifactId>
            <version>${jwt.version}</version>0.9.0
        </dependency>
```

## 二：生成token 

``` java 

@Component
public class JWTTokenUtil {

    @Value("${jwt.expire}")
    private long expire;
    @Value("${jwt.sign-key}")
    private String signKey;

    /**
     * 生成token
     * @param userVo
     * @return
     * @throws Exception
     */
    public String generateToken(UserVo userVo) throws Exception {
        return JWTHelper.generateToken(userVo,signKey,expire);
    }

    /**
     * 解析token获取token中的信息
     * @param token
     * @return
     * @throws Exception
     */
    public UserVo getInfoFromToken(String token) throws Exception {
        return JWTHelper.getInfoFromToken(token,signKey);
    }
}
```  
## 三：jwt工具类
``` java 
public class JWTHelper {

    /**
     * 密钥加密token
     *
     * @param userVo
     * @param signKey
     * @param expire
     * @return
     * @throws Exception
     */
    public static String generateToken(UserVo userVo, String signKey, long expire) throws Exception {
        String compactJws = Jwts.builder()
                .setSubject(userVo.getUserId())
                .claim(TokenMConstants.JWT_KEY_USER_ID, userVo.getUserId())
                .claim(TokenMConstants.JWT_KEY_NAME, userVo.getUserName()+System.currentTimeMillis())
                .setIssuedAt(new Date())
                .setExpiration(new Date(System.currentTimeMillis() + expire))
                .signWith(SignatureAlgorithm.HS256, signKey)
                .compact();
        return compactJws;
    }

    /**
     * 公钥解析token
     *
     * @param token
     * @return
     * @throws Exception
     */
    public static Jws<Claims> parserToken(String token, String signKey) throws Exception {
        Jws<Claims> claimsJws = Jwts.parser().setSigningKey(signKey).parseClaimsJws(token);
        return claimsJws;
    }

    /**
     * 获取token中的用户信息
     *
     * @param token
     * @param pubKeyPath
     * @return
     * @throws Exception
     */
    public static UserVo getInfoFromToken(String token, String pubKeyPath) throws Exception {
        Jws<Claims> claimsJws = parserToken(token, pubKeyPath);
        Claims body = claimsJws.getBody();
        return new UserVo(body.getSubject(), getObjectValue(body.get(TokenMConstants.JWT_KEY_USER_ID)), getObjectValue(body.get(TokenMConstants.JWT_KEY_NAME)));
    }
}

   public static String getObjectValue(Object obj){
        return obj==null?"":obj.toString();
    }
```

## 四：token 校验 
``` java  
try {
                    userVo = jwtTokenUtil.getInfoFromToken(token);
                } catch(ExpiredJwtException e) {
                    logger.info("[app]--->token过期失效："+e.getMessage());
                    //token过期失效
                    this.writerJson(response, TokenManiaErrorEnum.Error_9005.value,
                            TokenManiaErrorEnum.Error_9005.key.intValue());
                    return false;
                } catch (InvalidClaimException e) {
                    logger.info("[app]--->token已失效:"+e.getMessage());
                    //token失效
                    this.writerJson(response, TokenManiaErrorEnum.Error_9003.value,
                            TokenManiaErrorEnum.Error_9003.key.intValue());
                    return false;
                } catch (Exception e) {
                    logger.info("[app]--->token 验证失败:"+e.getMessage());
                    //token验证失败
                    this.writerJson(response, TokenManiaErrorEnum.Error_9006.value,
                            TokenManiaErrorEnum.Error_9006.key.intValue());
                    return false;
                }
```