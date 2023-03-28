# 서버 프로젝트에 Npgsql과 Dapper설치

VS2022 프로젝트 > NuGet패키지 관리자 > 찾아보기에서 **Npgsql**을 설치한다. (작성일 기준으로 7.0.2 버전이다.)

마찬가지로 **Dapper**도 설치해준다. (작성일 기준으로 2.0.123 버전이다.)

Npgsql은 .NET 애플리케이션에서 PostgreSQL 데이터베이스에 액세스하는 데 사용되는 공식 .NET 데이터 공급자 라이브러리!

Dapper는 .NET 개발자들이 데이터베이스 쿼리를 보다 쉽게 작성하고 관리할 수 있도록 도와주는 라이브러리!

# Shared 프로젝트에 데이터를 담을 클래스 만들기

![image](https://user-images.githubusercontent.com/87369656/228223206-be3a47ac-dc96-410e-850c-0a7cd67189e7.png)

이렇게 하여 RESTfulAPI에서 SELECT * FROM Feedback 쿼리를 실행하고 결과 데이터들을 받아 Feedback 클래스 객체에 넣어 Responce로 전달할 것이다. 

(이거 JSON인가? Postman을 써서 응답을 보면 그냥 배열 형태로 받아오긴한다. 이걸 JSON으로 보내려면 좀 연구해야될듯)

# 서버 프로젝트의 RESTfulAPI에 PostgreSQL 연결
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


연결에 대한 부분은 Npgsql이, 쿼리문을 만들고 실행하는 부분을 Dapper가 해준다.

# 데이터를 받아 클라이언트 프로젝트에서 출력하기

    <table class="table">
        <thead>
            <tr>
                <th>피드백 코드</th>
                <th>제출물 코드</th>
                <th>GPT의 피드백</th>
            </tr>
        </thead>
        <tbody>
            @foreach (var forecast in forecasts)
            {
                <tr>
                    <td>@forecast.Id</td>
                    <td>@forecast.Submission_id</td>
                    <td>@forecast.Gpt_feedback</td>
                </tr>
            }
        </tbody>
    </table>

    @code {
        private Feedback[]? forecasts;

        protected override async Task OnInitializedAsync()
        {
            forecasts = await Http.GetFromJsonAsync<Feedback[]>("WeatherForecast");
        }
    }

# 결과물
※PostgreSQL

![image](https://user-images.githubusercontent.com/87369656/228228888-5b62ba25-e60b-433e-a7fa-c2b6514605b8.png)

※Postman

![image](https://user-images.githubusercontent.com/87369656/228228843-b4967b80-6007-4c8c-8461-23b2863fce3b.png)

※Blazor 프론트 출력

![image](https://user-images.githubusercontent.com/87369656/228228921-d3ea444b-8636-4eff-9049-cec6ac915753.png)


