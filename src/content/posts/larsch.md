---
title: 浅谈简易 LARSCH 算法
published: 2026-09-29
description: 记简易 LARSCH 算法的分治流程及其在几道练习题上的应用。
tags: [算法, LARSCH, 决策单调性]
category: 算法
draft: false
---

写在前面： 貌似好像有好几种简易 LARSCH 的实现，但思路大抵是相同的。

## 算法流程

[参考资料](https://www.luogu.com.cn/article/vqf42hah)

记 $pos_i$ 表示 $i$ 的全局转移点（答案），$pos'_i,f'_i$ 表示在**只考虑**来自 $[0,l]$ 的转移时 $i$ 的转移点和答案。

考虑分治，`solve(l,r)` 表示 $[0,l]$ 的 $f,pos$ 都已经确定，现在求解 $(l,r]$，其中已知 $r$ 在**只考虑** $[0,l]$ 时的 $f',pos'$。

1. 由决策单调性，有 $pos_l\le pos'_{mid}\le pos'_r$，枚举 $pos_l\le i\le pos'_r$ 更新 $pos_{mid},f_{mid}$
2. 递归 `solve(l,mid)`
3. 利用 $(l,mid]$ 的信息更新 $pos_r,f_r$。(注意不是 $[pos_l,pos_{mid}]$)
4. 递归 `solve(mid,r)`

因此最开始的递归为 `solve(0,n)`。但有时候题目的答案统计会要求计算 $f_{n+1}$，此时要注意递归 `solve(0,n+1)`。

建议自行详细思考每一步的已知信息与新增信息，并注意边界。

## 练习题

### P3628 [APIO2010] 特别行动队

不难写出转移 $f_i=\displaystyle\max_{k<i}(f_k+W(k+1,i))$，其中 $W(l,r)$ 表示 $[l,r]$ 这些人组成一队的贡献。

显然满足四边形不等式。直接上 LARSCH 即可。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e6+5;
int n,A,B,C,a[N],sum[N];
int f[N],op[N];
inline int W(int l,int r){
    int s=sum[r]-sum[l-1];
    return A*s*s+B*s+C;
}
inline void upd(int i,int j){
    if(f[j]+W(j+1,i)>f[i])
        f[i]=f[j]+W(j+1,i),op[i]=j;
}
int cnt=0;
void solve(int l,int r){
    if(r-l<sum[n+1]=sum[n],=1)return ;
    int mid=(l+r)>>1;
    for(int i=op[l];i<=op[r];i++)upd(mid,i);
    solve(l,mid);
    for(int i=l+1;i<=mid;i++)upd(r,i);
    solve(mid,r);
}
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);
    cin>>n>>A>>B>>C;
    for(int i=1;i<=n;i++)cin>>a[i],sum[i]=sum[i-1]+a[i];
    for(int i=1;i<=n;i++)f[i]=-1e18;
    upd(n,0);//初始化
    solve(0,n);//求解
    cout<<f[n];
}
```

### CF868F Yet Another Minimization Problem

比较简单的 LARSCH+莫队

注意到 $W$ 可以用莫队高效求解，以及 $k$ 极小。

外层循环枚举 $k$，再利用 LARSCH 求解每个 $i\in n$

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e5+5;
int n,a[N];
int f[N][25],p[N][25];
struct node{
    int cnt[N],l,r,ans;
    node():l(1),r(0),ans(0){memset(a,0,sizeof a);}
    int upd(int s,int t){
        while(l>s)ans+=cnt[a[--l]]++;
        while(r<t)ans+=cnt[a[++r]]++;
        while(l<s)ans-=--cnt[a[l++]];
        while(r>t)ans-=--cnt[a[r--]];
        return ans;
    }
}A,B;
inline void check(int i,int j,int k,node &x){
    int v=f[j][k-1]+x.upd(j+1,i);
    if(v<f[i][k])f[i][k]=v,p[i][k]=j;
}
void solve(int l,int r,int k){
    if(r-l<=1)return ;
    int mid=(l+r)>>1;
    for(int i=p[l][k];i<=p[r][k];i++)
        check(mid,i,k,A);
    solve(l,mid,k);
    for(int i=l+1;i<=mid;i++)
        check(r,i,k,B);
    solve(mid,r,k);
}
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);
    int k;cin>>n>>k;
    for(int i=1;i<=n;i++)cin>>a[i];
    memset(f,0x3f,sizeof f);
    f[0][0]=0;
    for(int i=1;i<=k;i++)
        check(n,0,i,A),solve(0,n,i);
    cout<<f[n][k];
}
```

### AT_abc355_g [ABC355G] Baseball

wqs二分+LARSCH模板。

详细题解: [https://www.luogu.com.cn/article/3iw5frda](https://www.luogu.com.cn/article/3iw5frda)

由于区间的分界线是一个点，所以 $0,n+1$ 会成为需要考虑的点，  

此时需要处理 $n+1$ 的转移用来计算完整的答案，即 `solve(0,n+1)`。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=5e4+5,inf=1e18;
int n,m,mid,sum[N],sumi[N];
inline int w(int l,int r){
    if(l>r)return 0;
    if(l==1&&r==n)return inf;
    if(l==1)return sum[r]*(r+1)-sumi[r];
    if(r==n)return sumi[r]-sumi[l-1]-(l-1)*(sum[r]-sum[l-1]);
    int mid=(l+r)>>1;
    return sumi[mid]-sumi[l-1]-(sum[mid]-sum[l-1])*(l-1)
        +(r+1)*(sum[r]-sum[mid])-(sumi[r]-sumi[mid]);
}
int f[N],cnt[N],p[N];
inline void upd(int i,int j){
    int x=f[j]+w(j+1,i-1)+mid;
    if(x<f[i])f[i]=x,cnt[i]=cnt[j]+1,p[i]=j;
    else if(x==f[i]&&cnt[j]+1<cnt[i])
        cnt[i]=cnt[j]+1,p[i]=j;
}
void solve(int l,int r){
    if(r-l<=1)return ;
    int mid=(l+r)>>1;
    for(int i=p[l];i<=p[r];i++)
        upd(mid,i);
    solve(l,mid);
    for(int i=l+1;i<=mid;i++)
        upd(r,i);
    solve(mid,r);
}
bool check(){
    for(int i=1;i<=n+1;i++)
        f[i]=inf,cnt[i]=p[i]=0;
    upd(n+1,0);
    solve(0,n+1);
    return cnt[n+1]<=m;
}
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);
    cin>>n>>m,m++;
    for(int i=1;i<=n;i++)cin>>sum[i],sumi[i]=sumi[i-1]+sum[i]*i,sum[i]+=sum[i-1];
    int l=0,r=n*100000,ans=-1;
    while(l<=r){
        mid=(l+r)>>1;
        if(check())r=mid-1,ans=mid;
        else l=mid+1;
    }
    mid=ans,check();
    cout<<f[n+1]-mid*m;
}
```

### CF868F Yet Another Minimization Problem

### P9266 [PA 2022] Nawiasowe podziały

两道 wqs二分+LARSCH+莫队 的题。

### P6246 [IOI 2000] 邮局 加强版 加强版

wqs二分+LARSCH 的简单应用