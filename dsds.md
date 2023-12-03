### Works

#### 지도

- [x] 마커 클러스터화하기
- [x] 마커 중복 제거

### Learns

<details>
<summary>배열 객체 원소 중복 제거</summary>

#### filter + findIndex
```javascript
const distinctRestaurants = await restaurants.filter((r1, idx1) => {
  const name1 = r1.prcscitypointBsshnm;
  const lat1 = r1.lat;
  const lng1 = r1.lng;
  const idx2 = restaurants.findIndex((r2) => {
    const name2 = r2.prcscitypointBsshnm;
    const lat2 = r2.lat;
    const lng2 = r2.lng;

    return name1 === name2 && lat1 === lat2 && lng1 === lng2;
  });

  return idx1 === idx2;
});
```

</details>