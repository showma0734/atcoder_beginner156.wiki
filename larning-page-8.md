# 4/15

## beginner156の続き 問C:Rally

問題: https://atcoder.jp/contests/abc156/tasks/abc156_c

コード: https://github.com/showma0734/atcoder_beginner156/blob/master/C.rb

```
def valid?(n, arr)
  return false unless n.is_a?(Integer)
  return false unless arr.is_a?(Array)
  return false unless arr.all?{|obj| obj.is_a?(Integer)}
  return false if n < 1 || n > 100
  return false if arr.any?{|num| num < 1 || num > 100}
  return false if n != arr.size
  true
end

def rally(n, arr)
  return nil unless valid?(n, arr)
  ave = (arr.sum / n.to_f).round
  arr.map{|a| (a - ave)**2}.sum    
end
```

* arr.sumをn.to_fで割り、aroundで四者五入し、平均の値を変数に入れ、arrの値を平均で割り、その合計値を出した。


## beginner151にチャレンジ

* どちらも簡単な問題であった。
* nextメソッド、次の値を返す。

問題A: https://atcoder.jp/contests/abc151/tasks/abc151_a

コード: https://github.com/showma0734/atcoder_beginner151/blob/master/A.rb


問題B: https://atcoder.jp/contests/abc151/tasks/abc151_b

コード: https://github.com/showma0734/atcoder_beginner151/blob/master/B.rb


# 4/13

### 新しい問題にチャレンジしました。

## 問A:Beginner

問題: https://atcoder.jp/contests/abc156/tasks/abc156_a

コード: https://github.com/showma0734/atcoder_beginner156/blob/master/A.rb

```
def valid?(n, r)
  return false unless [n, r].all?{|obj| obj.is_a?(Integer)}
  return false if n < 1 || n > 100
  return false if r < 0 || r > 4111
  true
end

def rating(n, r)
  return nil unless valid?(n, r)
  return r + (10 - n)*100 if n < 10   
  r
end

```
* nが10以下の場合、100をかけそれを足す処理をする。

## 問B: Digits

問題: https://atcoder.jp/contests/abc156/tasks/abc156_b

コード: https://github.com/showma0734/atcoder_beginner156/blob/master/B.rb

```
def valid?(n, k)
  return false unless [n, k].all?{|obj| obj.is_a?(Integer)}
  return false if n < 1 || n > 10**9
  return false if k < 2 || k > 10
  true
end

def digits(n, k)
  return nil unless valid?(n, k)
  p n.to_s(k).size
  #count = 1
  # while n >= k do
  #  n /= k
  #  count += 1
  # end
  # count
end
```

* 最初はwhileでループ処理を用いて書いたが、s_to(n)でn進数に変換できることを知り、それを使い簡潔にした。
