Hay que lanzar las excepciones al inicio antes de empezar la aplicación
class Sql
{
	Sql(List<Generic>generic)
	protected sb=new StringBuilder();
	public virtual builder string getSql()
	{
		return sb.toString();
	}
}
class Insert :Sql
{
	override GetSql;
}
