# Npgsql과 Dapper설치

VS2022 프로젝트 > NuGet패키지 관리자 > 찾아보기에서 **Npgsql**을 설치한다. (작성일 기준으로 7.0.2 버전이다.)

마찬가지로 Dapper도 설치해준다. (작성일 기준으로 2.0.123 버전이다.)

Npgsql은 .NET 애플리케이션에서 PostgreSQL 데이터베이스에 액세스하는 데 사용되는 공식 .NET 데이터 공급자 라이브러리!

Dapper는 .NET 개발자들이 데이터베이스 쿼리를 보다 쉽게 작성하고 관리할 수 있도록 도와주는 라이브러리!

# RESTfulAPI에 PostgreSQL 연결
        [HttpGet]
        public IEnumerable<Feedback> Get()
        {
            var connectionString = "Host=localhost;Username=postgres;Password=1234;Database=classhub";
            var connection = new NpgsqlConnection(connectionString);

            var query = "SELECT * FROM Feedback";
            var results = connection.Query<Feedback>(query);

            connection.Dispose();

            return results;
        }

