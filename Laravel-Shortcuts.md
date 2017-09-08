1. Simple mapping of columns using get:  `$results = Sirup::where("tahun", $year)->limit(1)->get(['sirupID AS ocid' , 'tahun as year']); `

