name: Build Glass Weather APK
on:
  workflow_dispatch:
permissions:
  contents: write
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Apply the weather widget patch
        run: |
          base64 -d > weather.patch <<'PATCH_END'
          ZGlmZiAtLWdpdCBhL2FwcC9idWlsZC5ncmFkbGUua3RzIGIvYXBwL2J1aWxkLmdyYWRsZS5rdHMKaW5kZXggYjg5NTA0ZS4uZTc2
          ZThmYSAxMDA2NDQKLS0tIGEvYXBwL2J1aWxkLmdyYWRsZS5rdHMKKysrIGIvYXBwL2J1aWxkLmdyYWRsZS5rdHMKQEAgLTE5LDgg
          KzE5LDggQEAgYW5kcm9pZCB7CiAgICAgY29tcGlsZVNkayA9IDM2CiAKICAgICBkZWZhdWx0Q29uZmlnIHsKLSAgICAgICAgLy8g
          UGxhY2Vob2xkZXIgaWQ6IGZpbmFsIG5hbWUgYW5kIHBhY2thZ2UgaWQgYXJlIHN0aWxsIG9wZW4gKHNwZWMsIE9wZW4gcXVlc3Rp
          b25zKS4KLSAgICAgICAgYXBwbGljYXRpb25JZCA9ICJjb20ua2V2aW4uZ2xhc3NsYXVuY2hlciIKKyAgICAgICAgLy8gV2VhdGhl
          ciBmb3JrOiBpdHMgb3duIHBhY2thZ2UgaWQsIHNvIHRoZSBvcmlnaW5hbCBHbGFzcyBjYW4gc3RheSBpbnN0YWxsZWQgYmVzaWRl
          IGl0LgorICAgICAgICBhcHBsaWNhdGlvbklkID0gImNvbS5rZXZpbi5nbGFzc2xhdW5jaGVyLnd4IgogICAgICAgICBtaW5TZGsg
          PSAyOAogICAgICAgICB0YXJnZXRTZGsgPSAzNgogICAgICAgICB2ZXJzaW9uQ29kZSA9IDQKZGlmZiAtLWdpdCBhL2FwcC9zcmMv
          bWFpbi9qYXZhL2NvbS9rZXZpbi9nbGFzc2xhdW5jaGVyL2RhdGEvTGF1bmNoZXJQcmVmcy5rdCBiL2FwcC9zcmMvbWFpbi9qYXZh
          L2NvbS9rZXZpbi9nbGFzc2xhdW5jaGVyL2RhdGEvTGF1bmNoZXJQcmVmcy5rdAppbmRleCA1NzE4MmZlLi4yNTA1YzMyIDEwMDY0
          NAotLS0gYS9hcHAvc3JjL21haW4vamF2YS9jb20va2V2aW4vZ2xhc3NsYXVuY2hlci9kYXRhL0xhdW5jaGVyUHJlZnMua3QKKysr
          IGIvYXBwL3NyYy9tYWluL2phdmEvY29tL2tldmluL2dsYXNzbGF1bmNoZXIvZGF0YS9MYXVuY2hlclByZWZzLmt0CkBAIC02Myw3
          ICs2Myw3IEBAIGNsYXNzIExhdW5jaGVyUHJlZnMocHJpdmF0ZSB2YWwgY29udGV4dDogQ29udGV4dCkgewogICAgICAgICAgICAg
          aG9tZVNldHVwU2VlbiA9IHBbS2V5cy5ob21lU2V0dXBTZWVuXSA/OiBkLmhvbWVTZXR1cFNlZW4sCiAgICAgICAgICAgICB3ZWF0
          aGVyT24gPSBwW0tleXMud2VhdGhlck9uXSA/OiBkLndlYXRoZXJPbiwKICAgICAgICAgICAgIHRlbXBVbml0ID0gVGVtcFVuaXQu
          ZW50cmllcy5maXJzdE9yTnVsbCB7IGl0Lm5hbWUgPT0gcFtLZXlzLnRlbXBVbml0XSB9ID86IGQudGVtcFVuaXQsCi0gICAgICAg
          ICAgICB3ZWF0aGVyQ2l0eSA9IHJlYWRDaXR5KHApLAorICAgICAgICAgICAgd2VhdGhlckNpdHkgPSByZWFkQ2l0eShwKSA/OiBk
          LndlYXRoZXJDaXR5LAogICAgICAgICAgICAgd2VhdGhlclVzZURldmljZUxvY2F0aW9uID0gcFtLZXlzLndlYXRoZXJEZXZpY2VM
          b2NhdGlvbl0gPzogZC53ZWF0aGVyVXNlRGV2aWNlTG9jYXRpb24sCiAgICAgICAgICkKICAgICB9LmRpc3RpbmN0VW50aWxDaGFu
          Z2VkKCkKZGlmZiAtLWdpdCBhL2FwcC9zcmMvbWFpbi9qYXZhL2NvbS9rZXZpbi9nbGFzc2xhdW5jaGVyL2RhdGEvUHJlZnMua3Qg
          Yi9hcHAvc3JjL21haW4vamF2YS9jb20va2V2aW4vZ2xhc3NsYXVuY2hlci9kYXRhL1ByZWZzLmt0CmluZGV4IGZlYmUxNjMuLjAx
          NjM5ZDkgMTAwNjQ0Ci0tLSBhL2FwcC9zcmMvbWFpbi9qYXZhL2NvbS9rZXZpbi9nbGFzc2xhdW5jaGVyL2RhdGEvUHJlZnMua3QK
          KysrIGIvYXBwL3NyYy9tYWluL2phdmEvY29tL2tldmluL2dsYXNzbGF1bmNoZXIvZGF0YS9QcmVmcy5rdApAQCAtNTgsOCArNTgs
          OCBAQCBkYXRhIGNsYXNzIFByZWZzKAogICAgIHZhbCBhcHBPcmRlcjogQXBwT3JkZXIgPSBBcHBPcmRlci5Nb3N0VXNlZCwKICAg
          ICB2YWwgaG9tZVNldHVwU2VlbjogQm9vbGVhbiA9IGZhbHNlLAogICAgIHZhbCB3ZWF0aGVyT246IEJvb2xlYW4gPSB0cnVlLAot
          ICAgIHZhbCB0ZW1wVW5pdDogVGVtcFVuaXQgPSBUZW1wVW5pdC5mb3JDb3VudHJ5KExvY2FsZS5nZXREZWZhdWx0KCkuY291bnRy
          eSksCi0gICAgdmFsIHdlYXRoZXJDaXR5OiBDaXR5PyA9IG51bGwsCisgICAgdmFsIHRlbXBVbml0OiBUZW1wVW5pdCA9IFRlbXBV
          bml0LkZhaHJlbmhlaXQsCisgICAgdmFsIHdlYXRoZXJDaXR5OiBDaXR5PyA9IENpdHkoIlNhbiBKdWFuLCBQdWVydG8gUmljbyIs
          IDE4LjQ3LCAtNjYuMTEpLAogICAgIHZhbCB3ZWF0aGVyVXNlRGV2aWNlTG9jYXRpb246IEJvb2xlYW4gPSBmYWxzZSwKICkKIApk
          aWZmIC0tZ2l0IGEvYXBwL3NyYy9tYWluL2phdmEvY29tL2tldmluL2dsYXNzbGF1bmNoZXIvaG9tZS9Ib21lVG9wLmt0IGIvYXBw
          L3NyYy9tYWluL2phdmEvY29tL2tldmluL2dsYXNzbGF1bmNoZXIvaG9tZS9Ib21lVG9wLmt0CmluZGV4IDAzYTUzZGUuLjQ0ZGNj
          YmMgMTAwNjQ0Ci0tLSBhL2FwcC9zcmMvbWFpbi9qYXZhL2NvbS9rZXZpbi9nbGFzc2xhdW5jaGVyL2hvbWUvSG9tZVRvcC5rdAor
          KysgYi9hcHAvc3JjL21haW4vamF2YS9jb20va2V2aW4vZ2xhc3NsYXVuY2hlci9ob21lL0hvbWVUb3Aua3QKQEAgLTExLDExICsx
          MSwxNCBAQCBpbXBvcnQgYW5kcm9pZHguY29tcG9zZS51aS5Nb2RpZmllcgogaW1wb3J0IGFuZHJvaWR4LmNvbXBvc2UudWkuZHJh
          dy5hbHBoYQogaW1wb3J0IGFuZHJvaWR4LmNvbXBvc2UudWkucGxhdGZvcm0udGVzdFRhZwogaW1wb3J0IGFuZHJvaWR4LmNvbXBv
          c2UudWkudW5pdC5EcAoraW1wb3J0IGFuZHJvaWR4LmNvbXBvc2UudWkudW5pdC5kcAogaW1wb3J0IGNvbS5rZXZpbi5nbGFzc2xh
          dW5jaGVyLmFwcHMuQXBwRW50cnkKIGltcG9ydCBjb20ua2V2aW4uZ2xhc3NsYXVuY2hlci5hcHBzLkJhbm5lckNhY2hlCiBpbXBv
          cnQgY29tLmtldmluLmdsYXNzbGF1bmNoZXIubW90aW9uLkRpcmVjdGlvblRyYWNrZXIKIGltcG9ydCBjb20ua2V2aW4uZ2xhc3Ns
          YXVuY2hlci5zaGVsZi5Ub3BTaGVsZgogaW1wb3J0IGNvbS5rZXZpbi5nbGFzc2xhdW5jaGVyLnVpLlRlc3RUYWdzCitpbXBvcnQg
          Y29tLmtldmluLmdsYXNzbGF1bmNoZXIud2VhdGhlci5Ib21lV2VhdGhlcldpZGdldAoraW1wb3J0IGNvbS5rZXZpbi5nbGFzc2xh
          dW5jaGVyLndlYXRoZXIuaGFzV2lkZ2V0RGF0YQogaW1wb3J0IGNvbS5rZXZpbi5nbGFzc2xhdW5jaGVyLndlYXRoZXIucmVtZW1i
          ZXJXZWF0aGVyTm93CiAKIC8qKiBIZWlnaHQgb2YgdGhlIGxpc3QncyB0b3AgaXRlbTogd2l0aCB0aGUgdG9wIHNoZWxmLCBvciBq
          dXN0IHRoZSBzdGF0dXMgY29ybmVyLiAqLwpAQCAtMzcsOSArNDAsMjEgQEAgZnVuIEhvbWVUb3AoCiAgICAgb25PcGVuV2VhdGhl
          cjogKCkgLT4gVW5pdCwKICAgICBmb2N1c01lbW9yeTogRm9jdXNNZW1vcnksCiApIHsKKyAgICB2YWwgd2VhdGhlciA9IHJlbWVt
          YmVyV2VhdGhlck5vdygpCisgICAgLy8gVGhlIHdlYXRoZXIgd2lkZ2V0IG5lZWRzIHRoZSB0YWxsIHRvcCBhcmVhOyBpdCB0YWtl
          cyB0aGUgdHdvIHJpZ2h0LWhhbmQgY29sdW1ucywgc28gdGhlIFJlY2VudCByb3cga2VlcHMgZm91ciB0aWxlcy4KKyAgICB2YWwg
          d2lkZ2V0ID0gc3RhdGUudG9wU2hlbGYgJiYgaGFzV2lkZ2V0RGF0YSh3ZWF0aGVyKQogICAgIEJveChNb2RpZmllci5maWxsTWF4
          V2lkdGgoKS5oZWlnaHQodG9wQXJlYUhlaWdodChzdGF0ZS50b3BTaGVsZikpKSB7CiAgICAgICAgIGlmIChzdGF0ZS50b3BTaGVs
          ZikgewotICAgICAgICAgICAgVG9wU2hlbGYoZG9ja0ZvY3VzLnNoZWxmQXBwLCBzdGF0ZS5yZWNlbnRzLCBiYW5uZXJzLCB0cmFj
          a2VyLCBvbkxhdW5jaCwgTW9kaWZpZXIuZmlsbE1heFNpemUoKSkKKyAgICAgICAgICAgIFRvcFNoZWxmKAorICAgICAgICAgICAg
          ICAgIGRvY2tGb2N1cy5zaGVsZkFwcCwgc3RhdGUucmVjZW50cywgYmFubmVycywgdHJhY2tlciwgb25MYXVuY2gsIE1vZGlmaWVy
          LmZpbGxNYXhTaXplKCksCisgICAgICAgICAgICAgICAgbWF4UmVjZW50cyA9IGlmICh3aWRnZXQpIEhvbWVMYXlvdXQuQ09MVU1O
          UyAtIDIgZWxzZSBIb21lTGF5b3V0LkNPTFVNTlMsCisgICAgICAgICAgICApCisgICAgICAgIH0KKyAgICAgICAgaWYgKHdpZGdl
          dCAmJiB3ZWF0aGVyICE9IG51bGwpIHsKKyAgICAgICAgICAgIEhvbWVXZWF0aGVyV2lkZ2V0KAorICAgICAgICAgICAgICAgIHdl
          YXRoZXIsCisgICAgICAgICAgICAgICAgTW9kaWZpZXIuYWxpZ24oQWxpZ25tZW50LlRvcEVuZCkucGFkZGluZyh0b3AgPSBIb21l
          TGF5b3V0LlN0YXR1c0luc2V0ICsgNTIuZHApLmFscGhhKGlmIChjb250cm9sc09wZW4pIDBmIGVsc2UgMWYpLAorICAgICAgICAg
          ICAgKQogICAgICAgICB9CiAgICAgICAgIFN0YXR1c0Nvcm5lcigKICAgICAgICAgICAgIHN0YXRlLmNsb2NrMjQsIGFjdGl2ZSA9
          IGZhbHNlLCBvbk9wZW5Db250cm9scywKQEAgLTQ4LDcgKzYzLDcgQEAgZnVuIEhvbWVUb3AoCiAgICAgICAgICAgICAgICAgLnBh
          ZGRpbmcodG9wID0gSG9tZUxheW91dC5TdGF0dXNJbnNldCkKICAgICAgICAgICAgICAgICAuYWxwaGEoaWYgKGNvbnRyb2xzT3Bl
          bikgMGYgZWxzZSAxZikKICAgICAgICAgICAgICAgICAudGVzdFRhZyhUZXN0VGFncy5TVEFUVVNfUElMTCksCi0gICAgICAgICAg
          ICB3ZWF0aGVyID0gcmVtZW1iZXJXZWF0aGVyTm93KCksCisgICAgICAgICAgICB3ZWF0aGVyID0gd2VhdGhlciwKICAgICAgICAg
          ICAgIG9uT3BlbldlYXRoZXIgPSBvbk9wZW5XZWF0aGVyLAogICAgICAgICAgICAgZm9jdXNNZW1vcnkgPSBmb2N1c01lbW9yeSwK
          ICAgICAgICAgKQpkaWZmIC0tZ2l0IGEvYXBwL3NyYy9tYWluL2phdmEvY29tL2tldmluL2dsYXNzbGF1bmNoZXIvc2hlbGYvVG9w
          U2hlbGYua3QgYi9hcHAvc3JjL21haW4vamF2YS9jb20va2V2aW4vZ2xhc3NsYXVuY2hlci9zaGVsZi9Ub3BTaGVsZi5rdAppbmRl
          eCAxMmNkNTFiLi5hMTQxYTVjIDEwMDY0NAotLS0gYS9hcHAvc3JjL21haW4vamF2YS9jb20va2V2aW4vZ2xhc3NsYXVuY2hlci9z
          aGVsZi9Ub3BTaGVsZi5rdAorKysgYi9hcHAvc3JjL21haW4vamF2YS9jb20va2V2aW4vZ2xhc3NsYXVuY2hlci9zaGVsZi9Ub3BT
          aGVsZi5rdApAQCAtNjUsOSArNjUsMTAgQEAgZnVuIFRvcFNoZWxmKAogICAgIHRyYWNrZXI6IERpcmVjdGlvblRyYWNrZXIsCiAg
          ICAgb25MYXVuY2g6IChBcHBFbnRyeSkgLT4gVW5pdCwKICAgICBtb2RpZmllcjogTW9kaWZpZXIgPSBNb2RpZmllciwKKyAgICBt
          YXhSZWNlbnRzOiBJbnQgPSBNQVhfU0hFTEZfUkVDRU5UUywKICkgewogICAgIHZhciBzaGVsZkZvY3VzIGJ5IHJlbWVtYmVyIHsg
          bXV0YWJsZVN0YXRlT2Y8QXBwRW50cnk/PihudWxsKSB9Ci0gICAgdmFsIHNob3duID0gc2hlbGZSZWNlbnRzKHJlY2VudHMpCisg
          ICAgdmFsIHNob3duID0gc2hlbGZSZWNlbnRzKHJlY2VudHMpLnRha2UobWF4UmVjZW50cykKICAgICB2YWwgZmVhdHVyZWQgPSBm
          ZWF0dXJlZEFwcChmb2N1c2VkLCBzaGVsZkZvY3VzLCBzaG93bikKICAgICBDb2x1bW4oCiAgICAgICAgIG1vZGlmaWVyCmRpZmYg
          LS1naXQgYS9hcHAvc3JjL21haW4vamF2YS9jb20va2V2aW4vZ2xhc3NsYXVuY2hlci93ZWF0aGVyL0hvbWVXZWF0aGVyV2lkZ2V0
          Lmt0IGIvYXBwL3NyYy9tYWluL2phdmEvY29tL2tldmluL2dsYXNzbGF1bmNoZXIvd2VhdGhlci9Ib21lV2VhdGhlcldpZGdldC5r
          dApuZXcgZmlsZSBtb2RlIDEwMDY0NAppbmRleCAwMDAwMDAwLi41NzFlYTg2Ci0tLSAvZGV2L251bGwKKysrIGIvYXBwL3NyYy9t
          YWluL2phdmEvY29tL2tldmluL2dsYXNzbGF1bmNoZXIvd2VhdGhlci9Ib21lV2VhdGhlcldpZGdldC5rdApAQCAtMCwwICsxLDk0
          IEBACitwYWNrYWdlIGNvbS5rZXZpbi5nbGFzc2xhdW5jaGVyLndlYXRoZXIKKworaW1wb3J0IGFuZHJvaWR4LmNvbXBvc2UuZm91
          bmRhdGlvbi5DYW52YXMKK2ltcG9ydCBhbmRyb2lkeC5jb21wb3NlLmZvdW5kYXRpb24uYmFja2dyb3VuZAoraW1wb3J0IGFuZHJv
          aWR4LmNvbXBvc2UuZm91bmRhdGlvbi5sYXlvdXQuQm94CitpbXBvcnQgYW5kcm9pZHguY29tcG9zZS5mb3VuZGF0aW9uLmxheW91
          dC5Db2x1bW4KK2ltcG9ydCBhbmRyb2lkeC5jb21wb3NlLmZvdW5kYXRpb24ubGF5b3V0LlJvdworaW1wb3J0IGFuZHJvaWR4LmNv
          bXBvc2UuZm91bmRhdGlvbi5sYXlvdXQuU3BhY2VyCitpbXBvcnQgYW5kcm9pZHguY29tcG9zZS5mb3VuZGF0aW9uLmxheW91dC5m
          aWxsTWF4V2lkdGgKK2ltcG9ydCBhbmRyb2lkeC5jb21wb3NlLmZvdW5kYXRpb24ubGF5b3V0LmhlaWdodAoraW1wb3J0IGFuZHJv
          aWR4LmNvbXBvc2UuZm91bmRhdGlvbi5sYXlvdXQucGFkZGluZworaW1wb3J0IGFuZHJvaWR4LmNvbXBvc2UuZm91bmRhdGlvbi5s
          YXlvdXQuc2l6ZQoraW1wb3J0IGFuZHJvaWR4LmNvbXBvc2UuZm91bmRhdGlvbi5sYXlvdXQud2lkdGgKK2ltcG9ydCBhbmRyb2lk
          eC5jb21wb3NlLmZvdW5kYXRpb24udGV4dC5CYXNpY1RleHQKK2ltcG9ydCBhbmRyb2lkeC5jb21wb3NlLnJ1bnRpbWUuQ29tcG9z
          YWJsZQoraW1wb3J0IGFuZHJvaWR4LmNvbXBvc2UucnVudGltZS5nZXRWYWx1ZQoraW1wb3J0IGFuZHJvaWR4LmNvbXBvc2UudWku
          QWxpZ25tZW50CitpbXBvcnQgYW5kcm9pZHguY29tcG9zZS51aS5Nb2RpZmllcgoraW1wb3J0IGFuZHJvaWR4LmNvbXBvc2UudWku
          Z3JhcGhpY3MuQ29sb3IKK2ltcG9ydCBhbmRyb2lkeC5jb21wb3NlLnVpLnBsYXRmb3JtLkxvY2FsQ29udGV4dAoraW1wb3J0IGFu
          ZHJvaWR4LmNvbXBvc2UudWkucGxhdGZvcm0udGVzdFRhZworaW1wb3J0IGFuZHJvaWR4LmNvbXBvc2UudWkucmVzLnN0cmluZ1Jl
          c291cmNlCitpbXBvcnQgYW5kcm9pZHguY29tcG9zZS51aS50ZXh0LnN0eWxlLlRleHRPdmVyZmxvdworaW1wb3J0IGFuZHJvaWR4
          LmNvbXBvc2UudWkudW5pdC5kcAoraW1wb3J0IGFuZHJvaWR4LmNvbXBvc2UudWkudW5pdC5zcAoraW1wb3J0IGFuZHJvaWR4Lmxp
          ZmVjeWNsZS5jb21wb3NlLmNvbGxlY3RBc1N0YXRlV2l0aExpZmVjeWNsZQoraW1wb3J0IGNvbS5rZXZpbi5nbGFzc2xhdW5jaGVy
          LkxhdW5jaGVyQXBwCitpbXBvcnQgY29tLmtldmluLmdsYXNzbGF1bmNoZXIuUgoraW1wb3J0IGNvbS5rZXZpbi5nbGFzc2xhdW5j
          aGVyLmRhdGEuVGVtcFVuaXQKK2ltcG9ydCBjb20ua2V2aW4uZ2xhc3NsYXVuY2hlci5nbGFzcy5nbGFzcworaW1wb3J0IGNvbS5r
          ZXZpbi5nbGFzc2xhdW5jaGVyLnNldHRpbmdzLnVpLlBhbmVsU3R5bGUKKworY29uc3QgdmFsIEhPTUVfV0VBVEhFUl9XSURHRVRf
          VEFHID0gImhvbWVfd2VhdGhlcl93aWRnZXQiCisKKy8qKiBUd28gaG9tZSBjb2x1bW5zIHdpZGUsIHNvIGl0cyByaWdodCBlZGdl
          IGxpbmVzIHVwIHdpdGggdGhlIHRpbGVzIGFuZCB0aGUgUXVpY2sgQ29udHJvbHMgYnV0dG9uLiAqLworcHJpdmF0ZSB2YWwgV2lk
          Z2V0V2lkdGggPSAyNzAuZHAKK3ByaXZhdGUgdmFsIFdpZGdldENvcm5lciA9IDIwLmRwCitwcml2YXRlIHZhbCBXaWRnZXRQYWRk
          aW5nID0gMTQuZHAKK3ByaXZhdGUgdmFsIFdpZGdldEdseXBoID0gMzQuZHAKK3ByaXZhdGUgdmFsIEJpZ1RlbXAgPSBQYW5lbFN0
          eWxlLlRpdGxlLmNvcHkoY29sb3IgPSBQYW5lbFN0eWxlLlRleHQsIGZvbnRTaXplID0gNDAuc3AsIGxpbmVIZWlnaHQgPSA0NC5z
          cCkKKworLyoqIFRydWUgd2hlbiBbd2VhdGhlcl0gaGFzIGEgZm9yZWNhc3QgZGF5IGZvciB0aGUgd2lkZ2V0IHRvIHNob3cuICov
          CitmdW4gaGFzV2lkZ2V0RGF0YSh3ZWF0aGVyOiBXZWF0aGVyTm93Pyk6IEJvb2xlYW4gPSB3ZWF0aGVyPy5kZXRhaWxzPy5kYXlz
          Py5pc05vdEVtcHR5KCkgPT0gdHJ1ZQorCisvKioKKyAqIFRoZSBhbHdheXMtb24gd2VhdGhlciBjYXJkIHVuZGVyIHRoZSBzdGF0
          dXMgY29ybmVyOiBwbGFjZSwgdGVtcGVyYXR1cmUgd2l0aCB0aGUgc2t5IGdseXBoLCB0aGUKKyAqIGNvbmRpdGlvbiwgdG9kYXkn
          cyBoaWdoIGFuZCBsb3cgYW5kIHRoZSBjaGFuY2Ugb2YgcmFpbi4gRGlzcGxheSBvbmx5IChub3QgZm9jdXNhYmxlKSwgc28gdGhl
          CisgKiByZW1vdGUncyBuYXZpZ2F0aW9uIGlzIHVuY2hhbmdlZC4gUmVhZHMgdGhlIHNhbWUgW1dlYXRoZXJSZXBvc2l0b3J5XSBm
          bG93IGFzIHRoZSBjb3JuZXIncworICogY2Fwc3VsZSwgc28gaXQgYWRkcyBubyBleHRyYSBuZXR3b3JrIGNhbGxzIG9yIHRpbWVy
          cy4KKyAqLworQENvbXBvc2FibGUKK2Z1biBIb21lV2VhdGhlcldpZGdldCh3ZWF0aGVyOiBXZWF0aGVyTm93LCBtb2RpZmllcjog
          TW9kaWZpZXIgPSBNb2RpZmllcikgeworICAgIHZhbCB0b2RheSA9IHdlYXRoZXIuZGV0YWlscz8uZGF5cz8uZmlyc3RPck51bGwo
          KSA/OiByZXR1cm4KKyAgICB2YWwgcGxhY2UgPSByZW1lbWJlclBsYWNlTmFtZSgpCisgICAgdmFsIGdseXBoID0gV2VhdGhlckds
          eXBocy5mb3JDb25kaXRpb24od2VhdGhlci5jb25kaXRpb24pCisgICAgdmFsIHVuaXQgPSBpZiAod2VhdGhlci51bml0ID09IFRl
          bXBVbml0LkZhaHJlbmhlaXQpICJGIiBlbHNlICJDIgorICAgIENvbHVtbigKKyAgICAgICAgbW9kaWZpZXIKKyAgICAgICAgICAg
          IC50ZXN0VGFnKEhPTUVfV0VBVEhFUl9XSURHRVRfVEFHKQorICAgICAgICAgICAgLndpZHRoKFdpZGdldFdpZHRoKQorICAgICAg
          ICAgICAgLmdsYXNzKFdpZGdldENvcm5lcikKKyAgICAgICAgICAgIC5wYWRkaW5nKFdpZGdldFBhZGRpbmcpLAorICAgICkgewor
          ICAgICAgICBCYXNpY1RleHQoCisgICAgICAgICAgICBwbGFjZT8udGFrZUlmIHsgaXQuaXNOb3RCbGFuaygpIH0gPzogc3RyaW5n
          UmVzb3VyY2UoUi5zdHJpbmcud2VhdGhlcl95b3VyX2xvY2F0aW9uKSwKKyAgICAgICAgICAgIHN0eWxlID0gV2VhdGhlckNhcmRT
          dHlsZS5EZXRhaWwuY29weShjb2xvciA9IFBhbmVsU3R5bGUuVGV4dCwgZm9udFNpemUgPSAxNC5zcCksCisgICAgICAgICAgICBt
          YXhMaW5lcyA9IDEsIG92ZXJmbG93ID0gVGV4dE92ZXJmbG93LkVsbGlwc2lzLAorICAgICAgICApCisgICAgICAgIFJvdyhNb2Rp
          Zmllci5maWxsTWF4V2lkdGgoKSwgdmVydGljYWxBbGlnbm1lbnQgPSBBbGlnbm1lbnQuQ2VudGVyVmVydGljYWxseSkgeworICAg
          ICAgICAgICAgQmFzaWNUZXh0KHRlbXBlcmF0dXJlVGV4dCh3ZWF0aGVyLnRlbXBlcmF0dXJlKSArIHVuaXQsIHN0eWxlID0gQmln
          VGVtcCkKKyAgICAgICAgICAgIFNwYWNlcihNb2RpZmllci53ZWlnaHQoMWYpKQorICAgICAgICAgICAgQ2FudmFzKE1vZGlmaWVy
          LnNpemUoV2lkZ2V0R2x5cGgpKSB7IGdseXBoKENvbG9yLldoaXRlKSB9CisgICAgICAgIH0KKyAgICAgICAgQmFzaWNUZXh0KHN0
          cmluZ1Jlc291cmNlKGNvbmRpdGlvbkxhYmVsKHdlYXRoZXIuY29uZGl0aW9uKSksIHN0eWxlID0gV2VhdGhlckNhcmRTdHlsZS5M
          aW5lKQorICAgICAgICBCYXNpY1RleHQoCisgICAgICAgICAgICBzdHJpbmdSZXNvdXJjZShSLnN0cmluZy53ZWF0aGVyX3dpZGdl
          dF9oaWdoX2xvdywgdGVtcGVyYXR1cmVUZXh0KHRvZGF5LmhpZ2gpLCB0ZW1wZXJhdHVyZVRleHQodG9kYXkubG93KSksCisgICAg
          ICAgICAgICBzdHlsZSA9IFdlYXRoZXJDYXJkU3R5bGUuRGV0YWlsLCBtYXhMaW5lcyA9IDEsCisgICAgICAgICkKKyAgICAgICAg
          Qm94KE1vZGlmaWVyLnBhZGRpbmcodmVydGljYWwgPSA2LmRwKS5maWxsTWF4V2lkdGgoKS5oZWlnaHQoMS5kcCkuYmFja2dyb3Vu
          ZChDb2xvcigweDQwRkZGRkZGKSkpCisgICAgICAgIEJhc2ljVGV4dCgKKyAgICAgICAgICAgIHN0cmluZ1Jlc291cmNlKFIuc3Ry
          aW5nLndlYXRoZXJfd2lkZ2V0X3JhaW4sIHRvZGF5LnJhaW5DaGFuY2UpLAorICAgICAgICAgICAgc3R5bGUgPSBXZWF0aGVyQ2Fy
          ZFN0eWxlLkRldGFpbC5jb3B5KGNvbG9yID0gUGFuZWxTdHlsZS5UZXh0KSwgbWF4TGluZXMgPSAxLAorICAgICAgICApCisgICAg
          fQorfQorCisvKiogVGhlIHBpY2tlZCBjaXR5J3MgbmFtZSwgZWxzZSB0aGUgYXV0b21hdGljYWxseSBmb3VuZCBvbmU7IG51bGwg
          b3V0c2lkZSB0aGUgbGF1bmNoZXIgKGEgdGVzdCBob3N0KS4gKi8KK0BDb21wb3NhYmxlCitwcml2YXRlIGZ1biByZW1lbWJlclBs
          YWNlTmFtZSgpOiBTdHJpbmc/IHsKKyAgICB2YWwgYXBwID0gTG9jYWxDb250ZXh0LmN1cnJlbnQuYXBwbGljYXRpb25Db250ZXh0
          IGFzPyBMYXVuY2hlckFwcCA/OiByZXR1cm4gbnVsbAorICAgIHZhbCBwcmVmcyBieSBhcHAuY29udGFpbmVyLnByZWZzLnByZWZz
          LmNvbGxlY3RBc1N0YXRlV2l0aExpZmVjeWNsZShpbml0aWFsVmFsdWUgPSBudWxsKQorICAgIHZhbCBsb2NhdGVkIGJ5IGFwcC5j
          b250YWluZXIud2VhdGhlci5wbGFjZS5jb2xsZWN0QXNTdGF0ZVdpdGhMaWZlY3ljbGUoKQorICAgIHJldHVybiBwcmVmcz8ud2Vh
          dGhlckNpdHk/Lm5hbWUgPzogbG9jYXRlZC5hdXRvTmFtZQorfQpkaWZmIC0tZ2l0IGEvYXBwL3NyYy9tYWluL3Jlcy92YWx1ZXMv
          c3RyaW5ncy54bWwgYi9hcHAvc3JjL21haW4vcmVzL3ZhbHVlcy9zdHJpbmdzLnhtbAppbmRleCA0NmJlYTgxLi42MDM2NTNiIDEw
          MDY0NAotLS0gYS9hcHAvc3JjL21haW4vcmVzL3ZhbHVlcy9zdHJpbmdzLnhtbAorKysgYi9hcHAvc3JjL21haW4vcmVzL3ZhbHVl
          cy9zdHJpbmdzLnhtbApAQCAtMSw2ICsxLDYgQEAKIDw/eG1sIHZlcnNpb249IjEuMCIgZW5jb2Rpbmc9InV0Zi04Ij8+CiA8cmVz
          b3VyY2VzPgotICAgIDxzdHJpbmcgbmFtZT0iYXBwX25hbWUiPkdsYXNzPC9zdHJpbmc+CisgICAgPHN0cmluZyBuYW1lPSJhcHBf
          bmFtZSI+R2xhc3MgV2VhdGhlcjwvc3RyaW5nPgogICAgIDxzdHJpbmcgbmFtZT0ic2V0dGluZ3MiPlNldHRpbmdzPC9zdHJpbmc+
          CiAgICAgPHN0cmluZyBuYW1lPSJjYW5ub3Rfb3BlbiI+Q2FuXCd0IG9wZW4gJTEkczwvc3RyaW5nPgogPC9yZXNvdXJjZXM+CmRp
          ZmYgLS1naXQgYS9hcHAvc3JjL21haW4vcmVzL3ZhbHVlcy9zdHJpbmdzX3dlYXRoZXIueG1sIGIvYXBwL3NyYy9tYWluL3Jlcy92
          YWx1ZXMvc3RyaW5nc193ZWF0aGVyLnhtbAppbmRleCBhOWMxZjA0Li4xOTY5MzQwIDEwMDY0NAotLS0gYS9hcHAvc3JjL21haW4v
          cmVzL3ZhbHVlcy9zdHJpbmdzX3dlYXRoZXIueG1sCisrKyBiL2FwcC9zcmMvbWFpbi9yZXMvdmFsdWVzL3N0cmluZ3Nfd2VhdGhl
          ci54bWwKQEAgLTQxLDYgKzQxLDggQEAKICAgICA8c3RyaW5nIG5hbWU9IndlYXRoZXJfdW5hdmFpbGFibGUiPldlYXRoZXIgdW5h
          dmFpbGFibGU8L3N0cmluZz4KICAgICA8c3RyaW5nIG5hbWU9IndlYXRoZXJfZmVlbHNfbGlrZSI+RmVlbHMgbGlrZSAlMSRzPC9z
          dHJpbmc+CiAgICAgPHN0cmluZyBuYW1lPSJ3ZWF0aGVyX2hpZ2giPkggJTEkczwvc3RyaW5nPgorICAgIDxzdHJpbmcgbmFtZT0i
          d2VhdGhlcl93aWRnZXRfaGlnaF9sb3ciPkg6ICUxJHMgIEw6ICUyJHM8L3N0cmluZz4KKyAgICA8c3RyaW5nIG5hbWU9IndlYXRo
          ZXJfd2lkZ2V0X3JhaW4iPiUxJGQlJSBjaGFuY2Ugb2YgcmFpbjwvc3RyaW5nPgogICAgIDxzdHJpbmcgbmFtZT0id2VhdGhlcl9s
          b3ciPkwgJTEkczwvc3RyaW5nPgogICAgIDxzdHJpbmcgbmFtZT0id2VhdGhlcl9odW1pZGl0eSI+SHVtaWRpdHkgJTEkZCUlPC9z
          dHJpbmc+CiAgICAgPHN0cmluZyBuYW1lPSJ3ZWF0aGVyX3dpbmRfbXBoIj5XaW5kICUxJGQgbXBoPC9zdHJpbmc+Cg==
          PATCH_END
          git apply --verbose weather.patch
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - name: Prepare Android SDK (already on the runner)
        run: |
          SDKM="$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager"
          yes | "$SDKM" --licenses > /dev/null || true
          "$SDKM" "platforms;android-36" "build-tools;36.0.0"
      - uses: gradle/actions/setup-gradle@v4
      - name: Build APK
        run: ./gradlew :app:assembleRelease --no-daemon --stacktrace
      - name: Name the APK
        run: cp app/build/outputs/apk/release/app-release.apk glass-weather.apk
      - name: Publish release
        uses: softprops/action-gh-release@v2
        with:
          tag_name: weather-${{ github.run_number }}
          name: Glass Weather ${{ github.run_number }}
          files: glass-weather.apk
