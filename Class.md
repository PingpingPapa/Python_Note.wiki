# __functions
1. 두 객체의 크기 비교
    1. 사용예시
        
        x<y calls x.**lt**(y)
        
        x<=y calls x.**le**(y)
        
        x==y calls x.**eq**(y)
        
        x!=y calls x.**ne**(y)
        
        x>y calls x.**gt**(y)
        
        x>=y calls x.**ge**(y).
        
    2. 약자
        
        lt는 less than 으로 < 를,
        
        le는 less or equal로 <= 를,
        
        eq는 equal로 ==를,
        
        ne는 not equal로 !=를,
        
        gt는 great than으로 >를,
        
        ge는 great or equal로 >=를 의미합니다.


n1 == n3호출 n1.__eq__;
n3 == n1호출 n3.__eq__;
n1 != n3호출 n1.__ne__;
n3 != n1전화 n3.__ne__.