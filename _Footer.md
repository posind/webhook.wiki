Buat api get(url/phonenumber) dengan header token untuk mengecek kontak helpdesk dari user dengan response:

``` js
{
  "success": true,
  "data": {
    "fullname": "John Doe",
    "province": "Central Java",
    "regency": "Semarang",
    "district": "Banyumanik",
    "village": "Ngesrep",
    "contact_admin_regency": [
      {
        "fullname": "Admin Regency",
        "phone": "+628123456789"
      }
    ],
    "contact_admin_province": [
      {
        "fullname": "Admin Province",
        "phone": "+628987654321"
      }
    ]
  }
}
```