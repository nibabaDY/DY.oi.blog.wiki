# 题目描述
[骑士精神](https://www.luogu.org/recordnew/show/18520387)
# 解题思路
一看这个题，想不出什么神奇的方法，再想一下，直接搜索吧

搜索的顺序很显然，从空地开始，往八个方向进行搜索，如果某一次的操作能得到目标矩阵，就可以退出了

因为题目限制了最多$15$步，就很明显是`IDDFS`了，但如果只是限制一个上限深度还不够，仍然会超时
此时我们就需要用到**乐观估计函数**了，每一道题的乐观估计函数是不同的，针对这道题，如果在当前状态下要还原到目标矩阵，最理想的状态就是每用一步就可以让这个棋子到位，所以我们只需要统计当前矩阵和目标矩阵不同的元素个数来作为乐观估计函数就可以了
# 参考代码
```cpp
#include <cstdio>
#include <cstring>

template <class T>
T read() {
    T x = 0; T f = 1; char s = getchar();
    while(s < '0' || s > '9') {if(s == '-') f = -1; s = getchar();}
    while(s >= '0' && s <= '9') {x = (x << 3) + (x << 1) + s - 48; s = getchar();}
    return x * f;
}

template <typename T>
void wri(T x) {
    if(x < 0) {x = -x; putchar('-');}
    if(x / 10) wri(x / 10);
    putchar(x % 10 + 48);
}

template <typename T>
void write(T x, char s) {
    wri(x);
    putchar(s);
}

int n, sx, sy;
int dir[8][2] = {{1, 2}, {1, -2}, {-1, 2}, {-1, -2}, {2, 1}, {2, -1}, {-2, 1}, {-2, -1}};
char a[10][10], s[10][10] = {{'0', '0', '0', '0', '0', '0'}, {'0', '1', '1', '1', '1', '1'}, {'0', '0', '1', '1', '1', '1'}, {'0', '0', '0', '*', '1', '1'}, {'0', '0', '0', '0', '0', '1'}, {'0', '0', '0', '0', '0', '0'}};	//s为目标矩阵
bool f;

int check() {	//乐观估计函数
    int ret = 0;
    for(int i = 1;i <= 5;i ++)
        for(int j = 1;j <= 5;j ++)
            if(a[i][j] != s[i][j])
                ret ++;
    return ret;
}

bool inside(int x, int y) {
    if(x < 1 || x > 5 || y < 1 || y > 5) return 0;
    return 1;
}

void IDDFS(int nowDepth, int maxDepth, int x, int y) {
    if(nowDepth > maxDepth) return ;
    if(check() == 0) {f = 1; return ;}	//如果已经得到目标矩阵
    for(int i = 0;i <= 7;i ++) {
        int tx = x + dir[i][0];
        int ty = y + dir[i][1];
        if(! inside(tx, ty)) continue;
        a[x][y] = a[tx][ty], a[tx][ty] = '*';
        if(nowDepth + check() <= maxDepth)	//如果当前的深度加上最乐观的情况都会超过限制深度则退出，否则进行下一层搜索
            IDDFS(nowDepth + 1, maxDepth, tx, ty);
        a[tx][ty] = a[x][y], a[x][y] = '*';
        if(f) return ;
    }
}

int main() {
    scanf("%d", &n);
    while(n --) {
        f = 0;
        for(int i = 1;i <= 5;i ++) {
            scanf("\n");
            for(int j = 1;j <= 5;j ++)
                scanf("%c", &a[i][j]);
        }
        for(int i = 1;i <= 5;i ++)
            for(int j = 1;j <= 5;j ++)
                if(a[i][j] == '*')
                    sx = i, sy = j;
        for(int i = 0;i <= 15;i ++) {
            IDDFS(0, i, sx, sy);
            if(f) {
                write(i, '\n');
                break;
            }
        }
        if(! f)
            puts("-1");
    }
    return 0;
}
```