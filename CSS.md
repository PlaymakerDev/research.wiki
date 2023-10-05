## การใช้ class กับ id
เป็นการระบุตัวตนให้ html element ด้วย attribute id และ class เพื่อให้ selector เข้าถึง tag ที่ต้องการ style ได้ง่ายขึ้น

### ตัวอย่างการใช้งาน
```
<h1 id="main_title">This is largest heading</h1> <--- ระบุชื่อ tag ด้วย id
<p class="description">This is sample description</p> <--- ระบุชื่อ tag ด้วย class

#main_title { <--- syntax ของ CSS selector กรณีชี้ tag ที่ระบุ id ไว้
  font-style: italic;
}

.description { <--- syntax ของ CSS selector กรณีชี้ tag ที่ระบุ class ไว้
  margin: 0;
}
```

### attribute id vs attribute class
* id เป็น attribute ใช้ครั้งเดียว หลังจากการระบุชื่อแล้ว เราจะไม่ระบุซ้ำอีก
* class เป็น attribute ที่สามารถนำชื่อที่ระบุแล้วไปใช้กับ tag อื่นๆ ต่อได้

### สุดท้ายแล้ว
ถ้าตอบตามในทุกวันแล้ว แนะนำว่าใช้ **class** ดีกว่า เพราะว่าเราไม่รู้ว่าจะมีอะไรเปลี่ยนแปลงบ้างในอนาคต ลองนึกภาพว่าเราสร้าง tag ที่ระบุ id ไว้แล้ว แต่ในอนาคตเราต้องการที่จะสร้าง tag ที่ต้องการใช้ชื่อที่ระบุไว้แล้วเหมือนกัน นั่นหมายความว่าเราต้องกลับไปแก้ id => class กับ เปลี่ยน selector และจะยุ่งยากกว่านั้นถ้าเป็น project ใน scale ที่ใหญ่ขึ้น