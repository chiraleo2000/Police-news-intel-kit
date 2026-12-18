---
generated: true
date: 2026-12-18
pipeline: task-4
---
# ข้อมูลกราฟรายวัน ไซเบอร์ 2026-12-18

## เอนทิตีรอบนี้
- Units: Barracuda, Booking.com, Broadcom, ESET, Guardio, Reflectiz, ServiceNow, SonicWall, ThaiCERT, สกมช.
- People: ไม่มี
- Projects: Apple iOS-macOS, AuroraEx, Barracuda Email Security Gateway, GitLab, Google Chrome, PHP, ServiceNow AI Platform, SonicWall SMA 1000, VMware vCenter-ESX
- Places: ไม่มี

## timeline
- 2026-12-17T14:00 · 20261218-cyber-05 · ThaiCERT แจ้งเตือน GitLab แก้ช่องโหว่ Critical CVE-2026-151084 ใน ExifTool (CVSS 9.8) ไฟล์ภาพอันตรายอาจสั่งรันคำสั่งบนเซิร์ฟเวอร์ ให้อัปเดตเป็น 19.4.13 / 19.5.11 / 19.6.4
- 2026-12-17T15:00 · 20261218-cyber-04 · ThaiCERT แจ้งเตือน Google Chrome อัปเดตแก้ 236 ช่องโหว่ ระดับ Critical 22 รายการ เสี่ยงถูกสั่งรันคำสั่งเพียงเปิดเว็บอันตราย ให้อัปเดตเป็นรุ่น 159.0.8154.107/108 แล้วเปิดเบราว์เซอร์ใหม่
- 2026-12-17T15:36 · 20261218-cyber-12 · Barracuda เตือนช่องโหว่ Email Security Gateway CVE-2026-151754 (CVSS 9.2) ถูกโจมตีจริง ผู้โจมตีได้สิทธิ์ root ฝังไฟล์ถาวรและลบ log แพตช์ไม่ล้างร่องรอยเดิม
- 2026-12-17T16:00 · 20261218-cyber-06 · ThaiCERT แจ้งเตือนช่องโหว่ Apple เสี่ยงดักจับรหัสผ่านขณะพิมพ์ (CVE-2026-145401) และยกระดับสิทธิ์เป็น Root ให้อัปเดต iOS 27.3 / macOS 27.3 หรือรุ่น 26.7.4
- 2026-12-17T17:00 · 20261218-cyber-08 · ESET พบมัลแวร์ GhostBroker บน Android แพร่ผ่านแพลตฟอร์มลงทุนปลอม AuroraEx ในแนวโรแมนซ์สแกม ใช้ช่องโหว่ 133 โปรไฟล์ยึดสิทธิ์ root และมีมัลแวร์ iOS คู่กันขโมยกระเป๋าคริปโต
- 2026-12-17T19:57 · 20261218-cyber-13 · Reflectiz พบสกิมเมอร์ WebRTC ขโมยข้อมูลบัตรบนเว็บ 8 แห่งผ่าน jsDelivr ปลอมตัวเป็น Vue/jQuery/Bootstrap ผู้ดำเนินการเดียวกับแคมเปญ PaperCut
- 2026-12-18T03:19 · 20261218-cyber-07 · Booking.com แจ้งข้อมูลยืนยันตัวตนอาจรั่วจากผู้ให้บริการภายนอก ทั้งข้อมูลบัตรประจำตัว รูปถ่าย และผลการยืนยัน เตือนระวังฟิชชิงและการโอนเงิน
- 2026-12-18T09:00 · 20261218-cyber-03 · ThaiCERT แจ้งเตือน PHP ออกอัปเดตแก้ 15 ช่องโหว่ เป็นระดับ Critical 5 รายการ รวมบั๊กใน Apache module ที่ซ่อนมาตั้งแต่ปี 2546–2548 ให้อัปเดตเป็น 8.2.37 / 8.3.38 / 8.4.29 / 8.5.14 / 8.6.1
- 2026-12-18T12:18 · 20261218-cyber-11 · Broadcom แก้ช่องโหว่ VMware 13 รายการ รวม 4 รายการระดับ Critical ที่เสี่ยงรันโค้ดและหลุดออกจาก VM (VM escape) บน ESX, vCenter, Workstation และ Fusion
- 2026-12-18T12:21 · 20261218-cyber-09 · ServiceNow แก้ช่องโหว่ Critical CVE-2026-138442 (CVSS 9.3) หลุด sandbox รันโค้ดได้โดยไม่ต้องล็อกอิน ตรวจพบการโจมตีจำกัดก่อนแก้ไข
- 2026-12-18T12:21 · 20261218-cyber-10 · SonicWall เตือนช่องโหว่ Critical CVE-2026-152654 (CVSS 9.8) ใน SMA 1000 ข้ามการยืนยันตัวตนผ่าน management API สงสัยมีความพยายามโจมตีแล้ว แต่ยังไม่ยืนยัน

## merge_proposal
- status: proposed
- ไม่มีข้อเสนอรวมโหนดใหม่ในรอบนี้

## ข้อจำกัด
- รอบนี้เรียก brain_search / brain_timeline ผ่าน MCP ไม่ได้ ค้นคลัง feed.json แทน · related_cases ตั้งเฉพาะเหตุที่เป็นการติดตามผลหรือเกี่ยวข้องชัดเจนจากการค้น feed.json ที่เหลือ = []
- บช.สอท./ตร. ไม่มีบทบาทโดยตรงในเหตุของรอบนี้
